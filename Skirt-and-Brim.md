## GCode.cpp

```
GCode::process_layer(...)

    // Extrude skirt at the print_z of the raft layers and normal object layers not at the print_z of the interlaced support material layers.
    skirt_loops_per_extruder = first_layer ?
    Skirt::make_skirt_loops_per_extruder_1st_layer(print, layer_tools, m_skirt_done) :
    Skirt::make_skirt_loops_per_extruder_other_layers(print, layer_tools, m_skirt_done);

gcode += this->extrude_loop(loop, "skirt"sv, m_config.support_material_speed.value);

// Extrude brim with the extruder of the 1st region.
        if (!m_brim_done) {
            this->set_origin(0., 0.);
            m_avoid_crossing_perimeters.use_external_mp();
            for (const ExtrusionEntity *ee : print.brim().entities) {
                gcode += this->extrude_entity(*ee, "brim"sv,
                                              m_config.support_material_speed
                                                  .value);
            }
            m_brim_done = true;
            m_avoid_crossing_perimeters.use_external_mp(false);
            // Allow a straight travel move to the first object point.
            m_avoid_crossing_perimeters.disable_once();
        }
```

## Print.cpp

```
print->process();

if (this->has_skirt() && draft_shield) {
            // In case that draft shield is active, generate skirt first so brim
            // can be trimmed to make room for it.
            _make_skirt();
        }

if (this->has_brim()) {
            Polygons islands_area;
            m_brim = make_brim(*this, this->make_try_cancel(), islands_area);
            for (Polygon &poly : union_(this->first_layer_islands(), islands_area))
                append(m_first_layer_convex_hull.points, std::move(poly.points));
        }
```