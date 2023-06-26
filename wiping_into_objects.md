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

---

```
ToolOrdering 		atc_tool_ordering;
WipeTowerData           atc_wipe_tower_data{ atc_tool_ordering };
WipeTower atc_wipe_tower(fff_print.m_config, wipe_volumes, fff_print.m_wipe_tower_data.tool_ordering.first_extruder());
```





