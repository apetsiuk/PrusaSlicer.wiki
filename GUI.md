C:\src\PrusaSlicer\src\slic3r\GUI

![image](https://github.com/apetsiuk/PrusaSlicer/assets/35607411/b234eddb-c3b5-4f94-93ff-3373c5cbf906)

```
class GUI_App : public wxApp

class Preview : public wxPanel
```

![image](https://github.com/apetsiuk/PrusaSlicer/assets/35607411/57898465-3d6c-472f-bd60-6c329d0d3fb9)

---

```
class View3D : public wxPanel
{
    View3D(wxWindow* parent, Bed3D& bed, Model* model, DynamicPrintConfig* config, BackgroundSlicingProcess* process);
    void reload_scene(bool refresh_immediately, bool force_full_scene_refresh = false);
}

class Preview : public wxPanel
{
    DynamicPrintConfig* m_config;
    BackgroundSlicingProcess* m_process;
    GCodeProcessorResult* m_gcode_result;

    DoubleSlider::Control* m_layers_slider{ nullptr };
    DoubleSlider::Control* m_moves_slider{ nullptr };


    enum class OptionType : unsigned int
    {
        Travel,
        Wipe,
        Retractions,
        Unretractions,
        Seams,
        ToolChanges,
        ColorChanges,
        PausePrints,
        CustomGCodes,
        CenterOfGravity,
        Shells,
        ToolMarker,
        Legend
    };

    void load_print(bool keep_z_range = false);
    void reload_print(bool keep_volumes = false);
    void refresh_print();

    void update_moves_slider();
    void update_layers_slider(const std::vector<double>& layers_z, bool keep_z_range = false);
}

```

![image](https://github.com/apetsiuk/PrusaSlicer/assets/35607411/99a22e51-69d8-418f-9d65-7ac1582f3c8a)


new

![image](https://github.com/apetsiuk/PrusaSlicer/assets/35607411/376c650c-2e76-4e58-b1c3-cabb08a7347b)

added "Layer time (linear)" and "Layer time (logarithmic)"

old



