```
// Extrude the skirt, brim, support, perimeters, infill ordered by the extruders.
    for (unsigned int extruder_id : layer_tools.extruders)
    {
        gcode += (layer_tools.has_wipe_tower && m_wipe_tower) ?
            m_wipe_tower->tool_change(*this, extruder_id, extruder_id == layer_tools.extruders.back()) :
            this->set_extruder(extruder_id, print_z);
```


```
std::string WipeTowerIntegration::tool_change(GCode& gcodegen, int extruder_id, bool finish_layer)
    {
        std::string gcode;
        assert(m_layer_idx >= 0);
        if (gcodegen.writer().need_toolchange(extruder_id) || finish_layer) {
            if (m_layer_idx < (int)m_tool_changes.size()) {
                if (!(size_t(m_tool_change_idx) < m_tool_changes[m_layer_idx].size()))
                    throw Slic3r::RuntimeError("Wipe tower generation failed, possibly due to empty first layer.");

                // Calculate where the wipe tower layer will be printed. -1 means that print z will not change,
                // resulting in a wipe tower with sparse layers.
                double wipe_tower_z = -1;
                bool ignore_sparse = false;
                if (gcodegen.config().wipe_tower_no_sparse_layers.value) {
                    wipe_tower_z = m_last_wipe_tower_print_z;
                    ignore_sparse = (m_tool_changes[m_layer_idx].size() == 1 && m_tool_changes[m_layer_idx].front().initial_tool == m_tool_changes[m_layer_idx].front().new_tool && m_layer_idx != 0);
                    if (m_tool_change_idx == 0 && !ignore_sparse)
                        wipe_tower_z = m_last_wipe_tower_print_z + m_tool_changes[m_layer_idx].front().layer_height;
                }

                if (!ignore_sparse) {
                    gcode += append_tcr(gcodegen, m_tool_changes[m_layer_idx][m_tool_change_idx++], extruder_id, wipe_tower_z);
                    m_last_wipe_tower_print_z = wipe_tower_z;
                }
            }
        }
        return gcode;
    }
```

GCode.hpp

**class WipeTowerIntegration**

---

```
WipeTower atc_wipe_tower(fff_print.m_config, wipe_volumes, fff_print.m_wipe_tower_data.tool_ordering.first_extruder());

// Set the extruder & material properties at the wipe tower object.
for (size_t i = 0; i < number_of_extruders; ++i)
    atc_wipe_tower.set_extruder(i, fff_print.m_config);

// print_z, wipe_tower_layer_height, current_extruder_id, extruder_id, volume_to_wipe
atc_wipe_tower.plan_toolchange(0.2, 0.2, 1, 2, 15.0);

atc_wipe_tower_data.tool_changes.reserve(fff_print.m_wipe_tower_data.tool_ordering.layer_tools().size());
atc_wipe_tower.generate(atc_wipe_tower_data.tool_changes);

```

**m_plan is a part of wipe_tower object**

![image](https://user-images.githubusercontent.com/35607411/231237688-3452d0de-ab64-4480-a8a3-b1f1a3ed44aa.png)

![image](https://user-images.githubusercontent.com/35607411/231238849-674d04aa-662c-47e9-99df-b9dfc9e50ff0.png)







