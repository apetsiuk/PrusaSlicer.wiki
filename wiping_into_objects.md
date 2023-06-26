Wipe tower depends on the ordering of extruders, which in turn depends on everything. It also decides what the wipe_into_infill wipe_into_object features will do, and that too depends on many of the settings.

![image](https://user-images.githubusercontent.com/35607411/234876745-9d86a093-7b3c-4662-9593-0f4608d5e618.png)



- **Wipe into this object's infill** `[this->add("wipe_into_infill", coBool)]` -- Purging after toolchange will be done inside this object's infills. This lowers the amount of waste but may result in longer print time due to additional travel moves.
- **Wipe into this object** `[this->add("wipe_into_objects", coBool)]` -- Object will be used to purge the nozzle after a toolchange to save material that would otherwise end up in the wipe tower and decrease print time. The colors of the objects will be mixed as a result.




`object->config().wipe_into_objects`


```
// GCode/ToolOrdering.cpp 641

// Decides whether this entity could be overridden
bool WipingExtrusions::is_overriddable(const ExtrusionEntityCollection& eec, const PrintConfig& print_config, const PrintObject& object, const PrintRegion& region) const
{
    if (print_config.filament_soluble.get_at(m_layer_tools->extruder(eec, region)))
        return false;

    if (object.config().wipe_into_objects)
        return true;

    if (!region.config().wipe_into_infill || eec.role() != erInternalInfill)
        return false;

    return true;
}
```


# GCode/ToolOrdering.cpp

And down below in ToolOrdering.cpp

```
// Following function iterates through all extrusions on the layer, remembers those that could be used for wiping after toolchange
// and returns volume that is left to be wiped on the wipe tower.
float WipingExtrusions::mark_wiping_extrusions(const Print& print, unsigned int old_extruder, unsigned int new_extruder, float volume_to_wipe)
```


```
// Called after all toolchanges on a layer were mark_infill_overridden. There might still be overridable entities,
// that were not actually overridden. If they are part of a dedicated object, printing them with the extruder
// they were initially assigned to might mean violating the perimeter-infill order. We will therefore go through
// them again and make sure we override it.
void WipingExtrusions::ensure_perimeters_infills_order(const Print& print)
```


```
// Following function is called from GCode::process_layer and returns pointer to vector with information about which extruders should be used for given copy of this entity.
// If this extrusion does not have any override, nullptr is returned.
// Otherwise it modifies the vector in place and changes all -1 to correct_extruder_id (at the time the overrides were created, correct extruders were not known,
// so -1 was used as "print as usual").
// The resulting vector therefore keeps track of which extrusions are the ones that were overridden and which were not. If the extruder used is overridden,
// its number is saved as is (zero-based index). Regular extrusions are saved as -number-1 (unfortunately there is no negative zero).
const WipingExtrusions::ExtruderPerCopy* WipingExtrusions::get_extruder_overrides(const ExtrusionEntity* entity, int correct_extruder_id, size_t num_of_copies)
```

## LayerTool -> m_wiping_extrusions

```
WipingExtrusions& wiping_extrusions() {
        m_wiping_extrusions.set_layer_tools_ptr(this);
        return m_wiping_extrusions;
    }
```


```
// Group extrusions by an extruder, then by an object, an island and a region.
std::map<unsigned int, std::vector<GCode::ObjectByExtruder>> by_extruder;
bool is_anything_overridden = const_cast<LayerTools&>(layer_tools).wiping_extrusions().is_anything_overridden();
```




---

```
ToolOrdering 		atc_tool_ordering;
WipeTowerData           atc_wipe_tower_data{ atc_tool_ordering };
WipeTower atc_wipe_tower(fff_print.m_config, wipe_volumes, fff_print.m_wipe_tower_data.tool_ordering.first_extruder());
```


```
// Lets go through the wipe tower layers and determine pairs of extruder changes for each
// to pass to wipe_tower (so that it can use it for planning the layout of the tower)
                    {
                        unsigned int current_extruder_id = fff_print.m_wipe_tower_data.tool_ordering.all_extruders().back();

                        for (auto& layer_tools : fff_print.m_wipe_tower_data.tool_ordering.layer_tools()) { // for all layers
                            atc_temp_layer_idx += 1;
                            if (!layer_tools.has_wipe_tower) continue;
                            bool first_layer = &layer_tools == &fff_print.m_wipe_tower_data.tool_ordering.front();
                            wipe_tower.plan_toolchange((float)layer_tools.print_z, (float)layer_tools.wipe_tower_layer_height, current_extruder_id, current_extruder_id, false);
                            for (const auto extruder_id : layer_tools.extruders) {
                                atc_temp_extruder_idx += 1;
                                if ((first_layer && extruder_id == fff_print.m_wipe_tower_data.tool_ordering.all_extruders().back()) || extruder_id != current_extruder_id) {
                                    atc_temp_toolchange_idx += 1;
                                    float volume_to_wipe = wipe_volumes[current_extruder_id][extruder_id];             // total volume to wipe after this toolchange
                                    // Not all of that can be used for infill purging:
                                    volume_to_wipe -= (float)fff_print.m_config.filament_minimal_purge_on_wipe_tower.get_at(extruder_id);
                                    // try to assign some infills/objects for the wiping:
                                    volume_to_wipe = layer_tools.wiping_extrusions().mark_wiping_extrusions(fff_print, current_extruder_id, extruder_id, volume_to_wipe);
                                    // add back the minimal amount toforce on the wipe tower:
                                    volume_to_wipe += (float)fff_print.m_config.filament_minimal_purge_on_wipe_tower.get_at(extruder_id);
                                    // request a toolchange at the wipe tower with at least volume_to_wipe purging amount
                                    wipe_tower.plan_toolchange((float)layer_tools.print_z, (float)layer_tools.wipe_tower_layer_height, current_extruder_id, extruder_id, volume_to_wipe);
                                    current_extruder_id = extruder_id;
                                }
                            }
                            layer_tools.wiping_extrusions().ensure_perimeters_infills_order(fff_print);
                            if (&layer_tools == &fff_print.m_wipe_tower_data.tool_ordering.back() || (&layer_tools + 1)->wipe_tower_partitions == 0)
                                break;
                        }
                    }

                    // Generate the wipe tower layers.
                    fff_print.m_wipe_tower_data.tool_changes.reserve(fff_print.m_wipe_tower_data.tool_ordering.layer_tools().size());
                    wipe_tower.generate(fff_print.m_wipe_tower_data.tool_changes);
```


