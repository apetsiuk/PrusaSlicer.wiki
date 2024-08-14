commits [```1641b2b```](https://github.com/apetsiuk/PrusaSlicer/commit/1641b2b8140efaa7dff98d8da21de822fbb8d286), [```72a5d34```](https://github.com/apetsiuk/PrusaSlicer/commit/72a5d34cf1d8713db8811788fb29e4dab21207b5)

![Screenshot 2023-03-08 152545](https://user-images.githubusercontent.com/35607411/223842216-0f67bd8a-222e-49b7-914a-47e2b045c190.png)


To add a few variables to the PrusaSlicer GUI you have to modify the following files:

- slic3r/GUI/Tab.cpp
- libslic3r/PrintConfig.hpp
- libslic3r/PrintConfig.cpp
- libslic3r/Preset.cpp

----cpp

## Example:
![Screenshot 2023-03-07 182500](https://user-images.githubusercontent.com/35607411/223578318-789b0e47-618e-4cc1-9ec2-a93238c923f3.png)

**Tab.cpp**
```cpp
page = add_options_page(L("Tool Clustering"), "atc_tool_clustering.png"); // ../PrusaSlicer/resources/icons
    optgroup = page->new_optgroup(L("General parameters (experimental)"));
    optgroup->append_single_option_line("atc_enable_tool_clustering");
```

**PrintConfig.hpp**
```cpp
PRINT_CONFIG_CLASS_DEFINE(
    PrintObjectConfig,
    ((ConfigOptionBool,                atc_enable_tool_clustering))
```

**PrintConfig.cpp**
```cpp
// enable ATC tool clustering: bool checkbox
def = this->add("atc_enable_tool_clustering", coBool);
def->label = L("Enable tool clustering");
def->tooltip = L("This feature will enable the experimental ATC color layer batching algorithm.");
def->mode = comExpert;
def->set_default_value(new ConfigOptionBool(true));
```

**Preset.cpp**
```cpp
static std::vector<std::string> s_Preset_print_options {..., "atc_enable_tool_clustering", ... }
```

----

## Accessing new variables in code

![Screenshot 2023-03-08 155706](https://user-images.githubusercontent.com/35607411/223848196-28121f0f-97fa-4aa3-b319-d88bf26970b0.png)

```cpp
m_print_config.option<ConfigOptionBool>("atc_enable_tool_clustering")->value = true;

if (m_print_config.option<ConfigOptionBool>("atc_enable_tool_clustering")->value) {...}
```

OR
```cpp
double critical_intersection = print.m_objects[0]->config().atc_critical_intersection_area; // 0.5
```
