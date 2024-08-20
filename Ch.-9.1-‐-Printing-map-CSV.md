The result of the slicing process (printed map) can be illustrated as a table (see the figure below). This information is used to construct a dependency graph for further production optimization.

![image](https://github.com/user-attachments/assets/6eb4de9f-bbf6-46f9-9050-cbdea52c175e)

<details>
  <summary>The fabrication map can be created in ...\PrusaSlicer\src\libslic3r\GCode.cpp</summary>

```cpp
void GCode::atc_process_layers(Print& print, const ToolOrdering& tool_ordering, GCodeOutputStream& output_stream)
{
    bool ATC_soluble_supports = false;
    
    if (!ATC_soluble_supports) {
        this->layer_batch_labeling(print); // non-soluble supports
        this->ATC_plan_wipe_toolchange2(print); // non-soluble supports
    }

    if (ATC_soluble_supports) {
        this->layer_batch_labeling_soluble_supports(print); // soluble supports
        this->ATC_plan_wipe_toolchange2_soluble_supports(print); // non-soluble supports
    }

    std::cout << "********** FINAL MAP ************\n" << std::endl;
    this->ATC_printing_map.display(this->ATC_printing_map.gethead());
```
</details>


<details>
  <summary>CSV file export</summary>

```cpp
#include <iostream>
#include <stream>

//// EXPORT the FINAL MAP to CSV file
        std::ofstream myfile;
        myfile.open("FINAL_MAP.csv");
        myfile << "-=0101=-\n";
        myfile << "No.,Z height,Object,Support,RL,BL,R,Batch,Area,Perimeter,Shared perimeter,Intersection,\n";
        //myfile << "c,s,v,\n";
        struct gcode_printing_piece_UPD* csv_printing_piece;
        for (int i = 0; i < FINAL_MAP.get_count(); i++)
        {
            csv_printing_piece = FINAL_MAP.get_node(i);
            //int print_Rlayer_idx = obj_temp_piece->Rlayer;
            myfile 
                << std::to_string(i) <<","
                << std::to_string(csv_printing_piece->print_z) << ","
                << std::to_string(csv_printing_piece->object) << ","
                << std::to_string(csv_printing_piece->support) << ","
                << std::to_string(csv_printing_piece->Rlayer) << ","
                << std::to_string(csv_printing_piece->Blayer) << ","
                << std::to_string(csv_printing_piece->region) << ","
                << std::to_string(csv_printing_piece->batch) << ","
                << std::to_string(csv_printing_piece->area) << ","
                << std::to_string(csv_printing_piece->perimeter) << ","
                << std::to_string(csv_printing_piece->shared_perimeter) << ","
                << std::to_string(csv_printing_piece->intersection_self) << ","
                << "\n";
        }
        myfile << "end,of,FINAL,MAP\n";

        myfile.close();
```
</details>



