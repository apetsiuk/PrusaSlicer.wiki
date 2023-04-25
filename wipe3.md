### Create a wipe tower data structure

```
// print_z, wipe_tower_layer_height, old_extruder_id, new_extruder_id, volume_to_wipe
atc_wipe_tower.plan_toolchange(current_z_height, wipe_tower_layer_height, atc_old_tool, atc_new_tool, volume_to_wipe);

atc_wipe_tower_data.tool_changes.reserve(1);
atc_wipe_tower.generate(atc_wipe_tower_data.tool_changes);
```

![image](https://user-images.githubusercontent.com/35607411/234092976-6e543dd8-ed2c-48dc-a97e-eb83555b56e3.png)

![image](https://user-images.githubusercontent.com/35607411/234097060-4f3963ce-b043-4ae6-ab81-561001a08acf.png)

After wipe tower generation the gcode is stored in:
- **fff_print.m_wipe_tower_data.tool_changes[...][...].gcode** and in 
- **gcode.m_wipe_tower.m_tool_changes[...][...].gcode**. Both structures are the same.

This is just a placeholders, there is no z-height tracking and proper gcode stitching

![image](https://user-images.githubusercontent.com/35607411/234361027-815fca23-e3e2-41b9-8d1a-30e6c9801ef2.png)


---

### Insert the obtained gcode

```
if (gcode->m_wipe_tower && layer_tools.has_wipe_tower)
    gcode->m_wipe_tower->next_layer();
my_result = gcode->atc_process_layer(fff_print, layer.second, layer_tools, &layer == &layers_to_print.back(), &print_object_instances_ordering, print_region_idx, size_t(-1));
gfile.write(my_result.gcode);
```

Function gcode->m_wipe_tower->next_layer() `void next_layer() { ++ m_layer_idx; m_tool_change_idx = 0; }`

**Non-sequential mode:**
- gcode->atc_process_layer(fff_print,layer.second, layer_tools, &layer == &layers_to_print.back(), &print_object_instances_ordering, print_region_idx, size_t(-1));

**Sequential mode:**
- gcode->AP_process_layer(fff_print, { std::move(layer) }, fff_print.m_tool_ordering.tools_for_layer(layer.print_z()), &layer == &layers_to_print.back(), nullptr, 0, single_object_idx);

---

The actual gcode inserting is in the `GCode::process_layer(...)` function:

```
// Extrude the skirt, brim, support, perimeters, infill ordered by the extruders.
for (unsigned int extruder_id : layer_tools.extruders) {
    gcode += m_wipe_tower->tool_change(*this, extruder_id, extruder_id == layer_tools.extruders.back());
    ...
    gcode += this->extrude_infill(print, by_region_specific, false);
    gcode += this->extrude_perimeters(print, by_region_specific);
    ...


std::string WipeTowerIntegration::tool_change(GCode& gcodegen, int extruder_id, bool finish_layer)
{
    ...
    gcode += append_tcr(gcodegen, m_tool_changes[m_layer_idx][m_tool_change_idx++], extruder_id, wipe_tower_z);
    ...
}
```


---
### NB!

** Just to keep in mind: gfile.write(gcode->m_writer.travel_to_z(first_layer_height + gcode->m_config.z_offset.value, "Move to the first layer height"));
