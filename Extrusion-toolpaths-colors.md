GCodeProcessor.hpp

![image](https://github.com/apetsiuk/PrusaSlicer/assets/35607411/8d4f99c3-9805-4aa5-8063-b9382b51b5f5)

---

- [Tech ENABLE_PREVIEW_LAYER_TIME - Implementation of coloring toolpaths…](https://github.com/prusa3d/PrusaSlicer/commit/fd3d673a1ebf72b923f394e5788e1fdefe8a370c)
- [ENABLE_PREVIEW_LAYER_TIME -> Linear and logarithmic layer time visual…](https://github.com/prusa3d/PrusaSlicer/commit/f30fffa0bc0d5c4a978d94d2293185bb8e932a31)

![image](https://github.com/apetsiuk/PrusaSlicer/assets/35607411/bd425901-e9f7-4b81-a2e8-cf96a027c258)

---

# GCodeViewer.cpp "EViewType::Tool" appearance

- void GCodeViewer::**refresh**(const GCodeProcessorResult& gcode_result, const std::vector<std::string>& str_tool_colors){...}
- void GCodeViewer::**refresh_render_paths**(bool keep_sequential_current_first, bool keep_sequential_current_last) const {...}
- void GCodeViewer::**render_legend**(float& legend_height){...}


## void GCodeViewer::refresh_render_paths

- **case EViewType::Height:         { color = m_extrusions.ranges.height.get_color_at(path.height); break; }**
- case EViewType::Tool:           { color = m_tool_colors[path.extruder_id]; break; }


## void GCodeViewer::render_legend

- if (m_view_type == EViewType::Tool){...// calculate used filaments data}
- if (m_view_type == EViewType::FeatureType)
        append_headers({ _u8L(""), _u8L("Time"), _u8L("Percentage"), _u8L("Used filament") }, offsets);
- else if (m_view_type == EViewType::Tool)
        append_headers({ _u8L(""), _u8L("Used filament"), _u8L(""), _u8L("") }, offsets);
- case EViewType::Height:               { append_range(m_extrusions.ranges.height, 3); break; }
- case EViewType::Tool:  append_item(EItemType::Rect, m_tool_colors[extruder_id], _u8L("Extruder") + " " + std::to_string(extruder_id + 1), 
                        true, "", 0.0f, 0.0f, offsets, used_filaments_m[i], used_filaments_g[i]);


## Check *struct Ranges* at GCodeViewer.hpp

---

# Set the color for extrusions

- case EViewType::Height: { color = m_extrusions.ranges.height.get_color_at(path.height); break; }
- case EViewType::ATCLayerBatching: { color = m_extrusions.ranges.atc_batching.get_color_at(132); break; }


    
ColorRGBA GCodeViewer::Extrusions::Range::get_color_at(float value, EType type) const

(GCodeViewer.hpp): Slic3r::GUI::GCodeViewer::Path. Struct Path is used to identify different toolpath sub-types inside an IBuffer.

---

**GCode.cpp**

![image](https://github.com/apetsiuk/PrusaSlicer/assets/35607411/357bfaaa-0f7e-4ce5-91c2-fbdc8cbc15fe)

![image](https://github.com/apetsiuk/PrusaSlicer/assets/35607411/82681c44-1c1a-49c1-ac2e-32cde269a35e)

- std::string GCode::extrude_perimeters(const Print &print, const std::vector<ObjectByExtruder::Island::Region> &by_region)
- std::string GCode::extrude_entity(const ExtrusionEntity &entity, const std::string_view description, double speed)
- std::string GCode::extrude_path(ExtrusionPath path, std::string_view description, double speed)
- std::string GCode::_extrude(const ExtrusionPath &path, const std::string_view description, double speed)

inside _extrude():

```
    // extrude arc or line
    if (m_enable_extrusion_role_markers)
    {
        if (path.role() != m_last_extrusion_role)
        {
            m_last_extrusion_role = path.role();
            if (m_enable_extrusion_role_markers)
            {
                char buf[32];
                sprintf(buf, ";_EXTRUSION_ROLE:%d\n", int(m_last_extrusion_role));
                gcode += buf;
            }
        }
    }
```

---

**GCodeProcessor.cpp**

![image](https://github.com/apetsiuk/PrusaSlicer/assets/35607411/523bed53-2191-4e07-b242-fb9f0d02c273)


**GUI_Preview.cpp**

![image](https://github.com/apetsiuk/PrusaSlicer/assets/35607411/c95175b7-f956-4dd1-980f-e2c6dfbe53d7)

GCodeViewer.cpp

![image](https://github.com/apetsiuk/PrusaSlicer/assets/35607411/ab41d862-5931-41b8-b6aa-67519392334c)

![image](https://github.com/apetsiuk/PrusaSlicer/assets/35607411/82900d9d-40aa-4a91-8cdb-f2fa10a3b2c5)

![image](https://github.com/apetsiuk/PrusaSlicer/assets/35607411/f29139cd-edcb-4f8a-8484-c372648d4a45)

---

![image](https://github.com/apetsiuk/PrusaSlicer/assets/35607411/6e47dc7e-cf63-4eb6-9b29-1b2f347cf6d3)

![image](https://github.com/apetsiuk/PrusaSlicer/assets/35607411/421e9f38-6e4f-4d7b-b87b-028ba24d8e3e)


# GCodeProcessor

GCodeProcessor.hpp

![image](https://github.com/apetsiuk/PrusaSlicer/assets/35607411/8d2a3b3e-a4ac-47d9-9535-9888915a9a00)

![image](https://github.com/apetsiuk/PrusaSlicer/assets/35607411/7861b749-dfc8-4da6-8a47-872819047190)

![image](https://github.com/apetsiuk/PrusaSlicer/assets/35607411/50c843cb-1a46-4b07-9421-b231117edf46)

![image](https://github.com/apetsiuk/PrusaSlicer/assets/35607411/e475a02a-e19c-4f25-b063-2ae6beffabe2)

![image](https://github.com/apetsiuk/PrusaSlicer/assets/35607411/8d5edd81-b344-4786-b321-687428d55554)


