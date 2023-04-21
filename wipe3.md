### Create a wipe tower data structure

```
// print_z, wipe_tower_layer_height, old_extruder_id, new_extruder_id, volume_to_wipe
atc_wipe_tower.plan_toolchange(current_z_height, wipe_tower_layer_height, atc_old_tool, atc_new_tool, volume_to_wipe);

atc_wipe_tower_data.tool_changes.reserve(1);
atc_wipe_tower.generate(atc_wipe_tower_data.tool_changes);
```

### Insert the obtained gcode

```
if (gcode->m_wipe_tower && layer_tools.has_wipe_tower)
    gcode->m_wipe_tower->next_layer();
my_result = gcode->atc_process_layer(fff_print, layer.second, layer_tools, &layer == &layers_to_print.back(), &print_object_instances_ordering, print_region_idx, size_t(-1));
gfile.write(my_result.gcode);
```


After wipe tower generation the gcode is stored in:
- **fff_print.m_wipe_tower_data.tool_changes[...][...].gcode** and in 
- **gcode.m_wipe_tower.m_tool_changes[...][...].gcode**. Both structures are the same.

Function gcode->m_wipe_tower->next_layer()

```
void next_layer() { ++ m_layer_idx; m_tool_change_idx = 0; }
```

---

** Just to keep in mind: gfile.write(gcode->m_writer.travel_to_z(first_layer_height + gcode->m_config.z_offset.value, "Move to the first layer height"));
