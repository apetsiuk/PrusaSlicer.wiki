## Generate a list of printing pieces

```
void Print::layer_batch_labeling() {
    ATC_linked_list printing_map_initial, printing_map_batched;
    for (size_t L = 0; L < this->get_object(0)->layers().size(); L++) {
        for (size_t R = 0; R < this->m_print_regions.size(); R++)
        {
            if (this->get_object(0)->layers()[L]->regions()[R]->slices.surfaces.size() != 0)
            {
                printing_map_initial.append_node(L, R, 0, 0); // layer, region, state, batch
            }
        }
    }
```

![image](https://github.com/apetsiuk/PrusaSlicer/assets/35607411/2a6337b5-0077-4462-8a8a-8a26a716dc2a)


# But how do we know when to insert the supports??

![image](https://github.com/apetsiuk/PrusaSlicer/assets/35607411/f8c51d64-9753-4644-9602-b4d61b44becf)

![image](https://github.com/apetsiuk/PrusaSlicer/assets/35607411/e0e3ae26-33c0-498e-ac38-38339bb1ca8b)

GCode.cpp

![image](https://github.com/apetsiuk/PrusaSlicer/assets/35607411/2f27254e-d718-4dbb-97ff-f66c02ccc2d8)


### This is causing a vector out of range

std::vector<GCode::InstanceToPrint> instances_to_print = gcode->sort_print_object_instances(objects_by_extruder_it->second, { layer_to_print }, ordering, single_object_instance_idx);


![image](https://github.com/apetsiuk/PrusaSlicer/assets/35607411/efaf1acd-8add-4143-b7d4-99e64a6523ca)



```
if (instance_to_print.object_by_extruder.support != nullptr && !print_wipe_extrusions) {
                                gcode->m_layer = layer_to_print.support_layer;
                                gcode->m_object_layer_over_raft = false;
                                // support_extrusion_role is erSupportMaterial, erSupportMaterialInterface or erMixed for all extrusion paths.
                                //gcode_string += gcode->extrude_support(instance_to_print.object_by_extruder.support->chained_path_from(gcode->m_last_pos, instance_to_print.object_by_extruder.support_extrusion_role));
                                gcode_string += gcode->extrude_support(layer_to_print.support_layer->support_fills);
                                gcode->m_layer = layer_to_print.layer();
                                gcode->m_object_layer_over_raft = object_layer_over_raft;
                            }
```





```
if (instance_to_print.object_by_extruder.support != nullptr && !print_wipe_extrusions) {
                                gcode->m_layer = layer_to_print.support_layer;
                                gcode->m_object_layer_over_raft = false;
                                // support_extrusion_role is erSupportMaterial, erSupportMaterialInterface or erMixed for all extrusion paths.
                                gcode_string += gcode->extrude_support(instance_to_print.object_by_extruder.support->chained_path_from(gcode->m_last_pos, instance_to_print.object_by_extruder.support_extrusion_role));
                                gcode->m_layer = layer_to_print.layer();
                                gcode->m_object_layer_over_raft = object_layer_over_raft;
                            }
```

## gcode->extrude_support(...)

```
// GCode.cpp
std::string GCode::extrude_support(const ExtrusionEntityCollection &support_fills)
{
    static constexpr const auto support_label            = "support material"sv;
    static constexpr const auto support_interface_label  = "support material interface"sv;

    std::string gcode;
    if (! support_fills.entities.empty()) {
        const double  support_speed            = m_config.support_material_speed.value;
        const double  support_interface_speed  = m_config.support_material_interface_speed.get_abs_value(support_speed);
        for (const ExtrusionEntity *ee : support_fills.entities) {
            ExtrusionRole role = ee->role();
            assert(role == erSupportMaterial || role == erSupportMaterialInterface);
            const auto   label = (role == erSupportMaterial) ? support_label : support_interface_label;
            const double speed = (role == erSupportMaterial) ? support_speed : support_interface_speed;
            const ExtrusionPath *path = dynamic_cast<const ExtrusionPath*>(ee);
            if (path)
                gcode += this->extrude_path(*path, label, speed);
            else {
                const ExtrusionMultiPath *multipath = dynamic_cast<const ExtrusionMultiPath*>(ee);
                if (multipath)
                    gcode += this->extrude_multi_path(*multipath, label, speed);
                else {
                    const ExtrusionEntityCollection *eec = dynamic_cast<const ExtrusionEntityCollection*>(ee);
                    assert(eec);
                    if (eec)
                        gcode += this->extrude_support(*eec);
                }
            }
        }
    }
    return gcode;
}
```

## gcode->extrude_infill(...)
```

// Chain the paths hierarchically by a greedy algorithm to minimize a travel distance.
std::string GCode::extrude_infill(const Print &print, const std::vector<ObjectByExtruder::Island::Region> &by_region, bool ironing)
{
    std::string 		 gcode;
    ExtrusionEntitiesPtr extrusions;
    const auto           extrusion_name = ironing ? "ironing"sv : "infill"sv;
    for (const ObjectByExtruder::Island::Region &region : by_region)
        if (! region.infills.empty()) {
            extrusions.clear();
            extrusions.reserve(region.infills.size());
            for (ExtrusionEntity *ee : region.infills)
                if ((ee->role() == erIroning) == ironing)
                    extrusions.emplace_back(ee);
            if (! extrusions.empty()) {
                m_config.apply(print.get_print_region(&region - &by_region.front()).config());
                chain_and_reorder_extrusion_entities(extrusions, &m_last_pos);
                for (const ExtrusionEntity *fill : extrusions) {
                    auto *eec = dynamic_cast<const ExtrusionEntityCollection*>(fill);
                    if (eec) {
                        for (ExtrusionEntity *ee : eec->chained_path_from(m_last_pos).entities)
                            gcode += this->extrude_entity(*ee, extrusion_name);
                    } else
                        gcode += this->extrude_entity(*fill, extrusion_name);
                }
            }
        }
    return gcode;
}
```


## gcode->extrude_perimeters(...)

```
// Extrude perimeters: Decide where to put seams (hide or align seams).
std::string GCode::extrude_perimeters(const Print &print, const std::vector<ObjectByExtruder::Island::Region> &by_region)
{
    std::string gcode;
    for (const ObjectByExtruder::Island::Region &region : by_region)
        if (! region.perimeters.empty()) {
            m_config.apply(print.get_print_region(&region - &by_region.front()).config());

            for (const ExtrusionEntity* ee : region.perimeters)
                gcode += this->extrude_entity(*ee, comment_perimeter, -1.);
        }
    return gcode;
}
```


# const ExtrusionEntityCollection &support_fills


## Grid | Snug | Organic

![image](https://github.com/apetsiuk/PrusaSlicer/assets/35607411/5e8a3457-0d5b-4a61-9305-f0435515b9fe)

https://user-images.githubusercontent.com/33929324/214853855-d8629369-64a4-4c92-b475-b20193c8f89a.png



