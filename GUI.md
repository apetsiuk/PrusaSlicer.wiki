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


Search in commits "volumetric flow rate": https://github.com/search?q=org%3Aprusa3d+volumetric+flow+rate&type=commits

![image](https://github.com/apetsiuk/PrusaSlicer/assets/35607411/8be97366-20df-424d-9196-aa1bdfbe02e6)

![image](https://github.com/apetsiuk/PrusaSlicer/assets/35607411/0db978c7-69fc-4d34-bd6b-205aa3fa7281)


- [GCode Preview - Added visualization of volumetric flow rate](https://github.com/prusa3d/PrusaSlicer/commit/4a179c81d29eaad4dc3b4a107a31809b68615076)
- [Fix of slow update when dragging the vertical slider in G-code viewer](https://github.com/prusa3d/PrusaSlicer/commit/daa0bbdb0cfad984565bbd4a17940a65ef28650e)



---

### https://github.com/search?q=org%3Aprusa3d+layer+time&type=commits

![image](https://github.com/apetsiuk/PrusaSlicer/assets/35607411/f3a4014d-d5fc-49c5-8f3f-0dd53525503b)


- [Tech ENABLE_PREVIEW_LAYER_TIME - Implementation of coloring toolpaths…](https://github.com/prusa3d/PrusaSlicer/commit/fd3d673a1ebf72b923f394e5788e1fdefe8a370c)
- [ENABLE_PREVIEW_LAYER_TIME -> Linear and logarithmic layer time visual…](https://github.com/prusa3d/PrusaSlicer/commit/f30fffa0bc0d5c4a978d94d2293185bb8e932a31)
- [Added first layer print times to print statistics written at the end](https://github.com/prusa3d/PrusaSlicer/commit/e4c479aba44271632ca282b8c404411cdc9c13a7)


![image](https://github.com/apetsiuk/PrusaSlicer/assets/35607411/38e4422e-e13d-4d99-abdc-1a5c8fc42267)

https://github.com/prusa3d/PrusaSlicer/commit/4d483f323f732ceccf6e581e160b962aa49d09f5

---

## GUI_Preview.cpp

![image](https://github.com/apetsiuk/PrusaSlicer/assets/35607411/7bcd11e4-98b6-419f-a401-577ec08b2ae0)

![image](https://github.com/apetsiuk/PrusaSlicer/assets/35607411/81a3863b-8f66-4330-884c-ba08b00ab1b3)

![image](https://github.com/apetsiuk/PrusaSlicer/assets/35607411/68e99d85-a1db-458b-a5e6-2d1f0d27e4a3)

void Preview::load_print_as_fff(bool keep_z_range)

![image](https://github.com/apetsiuk/PrusaSlicer/assets/35607411/f108cbd7-3f50-494a-9dc3-841c689b3da5)

![image](https://github.com/apetsiuk/PrusaSlicer/assets/35607411/e9028140-ddac-4100-9848-b906dd576dc1)

![image](https://github.com/apetsiuk/PrusaSlicer/assets/35607411/c27069d4-dc24-49ec-9855-fbd44d99bf85)


https://github.com/prusa3d/PrusaSlicer/commit/7a0df4bcb487c6f6e6fd3d3505ee12a5416df368#diff-377a1e0a9bc41d63bbd9cba1acb0b03597488a60065b6d12105546925f2fc3fa

![image](https://github.com/apetsiuk/PrusaSlicer/assets/35607411/43976c9a-09f2-44cd-bc6e-d940e72e470f)

![image](https://github.com/apetsiuk/PrusaSlicer/assets/35607411/1681a2fd-976d-4f00-a09d-b061716d7aa8)

![image](https://github.com/apetsiuk/PrusaSlicer/assets/35607411/fee77668-12d7-4996-9c8b-49fa1068b048)

