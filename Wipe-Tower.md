
![Screenshot 2023-03-21 012105](https://user-images.githubusercontent.com/35607411/226524955-1cd11992-1812-4523-a624-52f1400f19e4.png)

**Main process**

```
// Print.cpp Slicing process, running at a background thread.
void Print::process()
{...
if (this->set_started(psWipeTower)) {
    m_wipe_tower_data.clear();
    m_tool_ordering.clear();
    if (this->has_wipe_tower()) {
        this->_make_wipe_tower();
    }
    this->set_done(psWipeTower);
}
...}
```

**Make wipe_tower**
```
void Print::_make_wipe_tower()
{
    m_wipe_tower_data.clear();
    std::vector<float> wiping_matrix(cast<float>(m_config.wiping_volumes_matrix.values));
    std::vector<std::vector<float>> wipe_volumes;
    const unsigned int number_of_extruders = (unsigned int)(sqrt(wiping_matrix.size())+EPSILON);
    for (unsigned int i = 0; i<number_of_extruders; ++i)
        wipe_volumes.push_back(std::vector<float>(wiping_matrix.begin()+i*number_of_extruders, wiping_matrix.begin()+(i+1)*number_of_extruders));

    // Initialize the wipe tower.
    WipeTower wipe_tower(m_config, wipe_volumes, m_wipe_tower_data.tool_ordering.first_extruder());

    // Set the extruder & material properties at the wipe tower object.
    for (size_t i = 0; i < number_of_extruders; ++ i)
        wipe_tower.set_extruder(i, m_config);

    m_wipe_tower_data.priming = Slic3r::make_unique<std::vector<WipeTower::ToolChangeResult>>(
        wipe_tower.prime((float)this->skirt_first_layer_height(), m_wipe_tower_data.tool_ordering.all_extruders(), false));

    // Lets go through the wipe tower layers and determine pairs of extruder changes for each
    // to pass to wipe_tower (so that it can use it for planning the layout of the tower)
    {
        unsigned int current_extruder_id = m_wipe_tower_data.tool_ordering.all_extruders().back();
        for (auto &layer_tools : m_wipe_tower_data.tool_ordering.layer_tools()) { // for all layers
            if (!layer_tools.has_wipe_tower) continue;
            bool first_layer = &layer_tools == &m_wipe_tower_data.tool_ordering.front();
            wipe_tower.plan_toolchange((float)layer_tools.print_z, (float)layer_tools.wipe_tower_layer_height, current_extruder_id, current_extruder_id, false);
            for (const auto extruder_id : layer_tools.extruders) {
                if ((first_layer && extruder_id == m_wipe_tower_data.tool_ordering.all_extruders().back()) || extruder_id != current_extruder_id) {
                    float volume_to_wipe = wipe_volumes[current_extruder_id][extruder_id];             // total volume to wipe after this toolchange
                    // Not all of that can be used for infill purging:
                    volume_to_wipe -= (float)m_config.filament_minimal_purge_on_wipe_tower.get_at(extruder_id);

                    // try to assign some infills/objects for the wiping:
                    volume_to_wipe = layer_tools.wiping_extrusions().mark_wiping_extrusions(*this, current_extruder_id, extruder_id, volume_to_wipe);

                    // add back the minimal amount toforce on the wipe tower:
                    volume_to_wipe += (float)m_config.filament_minimal_purge_on_wipe_tower.get_at(extruder_id);

                    // request a toolchange at the wipe tower with at least volume_to_wipe purging amount
                    wipe_tower.plan_toolchange((float)layer_tools.print_z, (float)layer_tools.wipe_tower_layer_height,
                                               current_extruder_id, extruder_id, volume_to_wipe);
                    current_extruder_id = extruder_id;
                }
            }
            layer_tools.wiping_extrusions().ensure_perimeters_infills_order(*this);
            if (&layer_tools == &m_wipe_tower_data.tool_ordering.back() || (&layer_tools + 1)->wipe_tower_partitions == 0)
                break;
        }
    }

    // Generate the wipe tower layers.
    m_wipe_tower_data.tool_changes.reserve(m_wipe_tower_data.tool_ordering.layer_tools().size());
    wipe_tower.generate(m_wipe_tower_data.tool_changes);
    m_wipe_tower_data.depth = wipe_tower.get_depth();
    m_wipe_tower_data.brim_width = wipe_tower.get_brim_width();

    // Unload the current filament over the purge tower.
    coordf_t layer_height = m_objects.front()->config().layer_height.value;
    if (m_wipe_tower_data.tool_ordering.back().wipe_tower_partitions > 0) {
        // The wipe tower goes up to the last layer of the print.
        if (wipe_tower.layer_finished()) {
            // The wipe tower is printed to the top of the print and it has no space left for the final extruder purge.
            // Lift Z to the next layer.
            wipe_tower.set_layer(float(m_wipe_tower_data.tool_ordering.back().print_z + layer_height), float(layer_height), 0, false, true);
        } else {
            // There is yet enough space at this layer of the wipe tower for the final purge.
        }
    } else {
        // The wipe tower does not reach the last print layer, perform the pruge at the last print layer.
        assert(m_wipe_tower_data.tool_ordering.back().wipe_tower_partitions == 0);
        wipe_tower.set_layer(float(m_wipe_tower_data.tool_ordering.back().print_z), float(layer_height), 0, false, true);
    }
    m_wipe_tower_data.final_purge = Slic3r::make_unique<WipeTower::ToolChangeResult>(
        wipe_tower.tool_change((unsigned int)(-1)));

    m_wipe_tower_data.used_filament = wipe_tower.get_used_filament();
    m_wipe_tower_data.number_of_toolchanges = wipe_tower.get_number_of_toolchanges();
}
```


**wipe_tower.generate(m_wipe_tower_data.tool_changes);**

```
// Processes vector m_plan and calls respective functions to generate G-code for the wipe tower
// Resulting ToolChangeResults are appended into vector "result"
void WipeTower::generate(std::vector<std::vector<WipeTower::ToolChangeResult>> &result)
{
...
std::vector<WipeTower::ToolChangeResult> layer_result;

result.emplace_back(std::move(layer_result));
...
}
```

### Inserting gcode from WipeTower::ToolChangeResult.gcode

```
// PrusaSlicer.cpp
print->process();

if (printer_technology == ptFFF) {
    if (m_print_config.option<ConfigOptionBool>("atc_enable_tool_clustering")->value == true) {
        print->layer_batch_labeling();
        fff_print.get_ATC_printing_map().display(fff_print.get_ATC_printing_map().gethead());
        outfile = fff_print.export_batched_gcode(outfile, nullptr, nullptr);
        outfile_final = fff_print.print_statistics().finalize_output_path(outfile);
     } else {
        outfile = fff_print.export_gcode(outfile, nullptr, nullptr);
        outfile_final = fff_print.print_statistics().finalize_output_path(outfile);
     }
}
```

**Batched**
```
std::string Print::export_batched_gcode(...)
{
    std::string path = this->output_filepath(path_template);
    std::unique_ptr<GCode> gcode(new GCode);
    gcode->do_batched_export(this, path.c_str(), result, thumbnail_cb);
    return path.c_str();
}

// gcode->do_batched_export(this, path.c_str(), result, thumbnail_cb);
this->_do_batched_export(*print, file, thumbnail_cb);


// Add each of the object's layers separately. Do all objects for each layer.
this->process_sequential_batched_layers(print, tool_ordering, collect_layers_to_print(object), *print_object_instance_sequential_active - object.instances().data(), file);
// Print all objects with the same print_z together. Sort layers by Z.
this->process_layers(print, tool_ordering, print_object_instances_ordering, layers_to_print, file);

```
**Regular**
```
std::string Print::export_gcode(...)
{
    std::string path = this->output_filepath(path_template);
    std::unique_ptr<GCode> gcode(new GCode);
    gcode->do_export(this, path.c_str(), result, thumbnail_cb);
    return path.c_str();
}

//gcode->do_export(this, path.c_str(), result, thumbnail_cb);
this->_do_export(*print, file, thumbnail_cb);

// Add each of the object's layers separately. Do all objects for each layer.
this->process_layers(print, tool_ordering, collect_layers_to_print(object), *print_object_instance_sequential_active - object.instances().data(), file);
// Print all objects with the same print_z together. Sort layers by Z.
this->process_layers(print, tool_ordering, print_object_instances_ordering, layers_to_print, file);
```

### Wipe tower does not work for sequential prints

```
// non-sequential mode: Sort layers by Z.
// All extrusion moves with the same top layer height are extruded uninterrupted.
std::vector<std::pair<coordf_t, std::vector<LayerToPrint>>> layers_to_print = collect_layers_to_print(print);
// Prusa Multi-Material wipe tower.
if (has_wipe_tower && ! layers_to_print.empty()) {
    m_wipe_tower.reset(new WipeTowerIntegration(print.config(), *print.wipe_tower_data().priming.get(), 
        print.wipe_tower_data().tool_changes, *print.wipe_tower_data().final_purge.get()));
    file.write(m_writer.travel_to_z(first_layer_height + m_config.z_offset.value, "Move to the first layer height"));
    if (print.config().single_extruder_multi_material_priming) {
        file.write(m_wipe_tower->prime(*this));
        // Verify, whether the print overaps the priming extrusions.
        {...}
            }
            print.throw_if_canceled();
     }
     // Process all layers of all objects (non-sequential mode) with a parallel pipeline:
     // Generate G-code, run the filters (vase mode, cooling buffer), run the G-code analyser
     // and export G-code into file.
     this->process_layers(print, tool_ordering, print_object_instances_ordering, layers_to_print, file);
     if (m_wipe_tower)
     // Purge the extruder, pull out the active filament.
     file.write(m_wipe_tower->finalize(*this));
    }
```


```
//GCode.cpp
void GCode::process_layers(
    const Print                                                         &print,
    const ToolOrdering                                                  &tool_ordering,
    const std::vector<const PrintInstance*>                             &print_object_instances_ordering,
    const std::vector<std::pair<coordf_t, std::vector<LayerToPrint>>>   &layers_to_print,
    GCodeOutputStream                                                   &output_stream)
{
    size_t layer_to_print_idx = 0;
    const auto generator = tbb::make_filter<void, GCode::LayerResult>(slic3r_tbb_filtermode::serial_in_order,
        [this, &print, &tool_ordering, &print_object_instances_ordering, &layers_to_print, &layer_to_print_idx](tbb::flow_control& fc) -> 
        GCode::LayerResult {
            const std::pair<coordf_t, std::vector<LayerToPrint>>& layer = layers_to_print[layer_to_print_idx++];
            const LayerTools& layer_tools = tool_ordering.tools_for_layer(layer.first);
            if (m_wipe_tower && layer_tools.has_wipe_tower)
                m_wipe_tower->next_layer();
            return this->process_layer(print, layer.second, layer_tools, &layer == &layers_to_print.back(), 
                &print_object_instances_ordering, size_t(-1));
        });
...
}
```