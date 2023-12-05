```
std::cout << "\n\nBuilding an initial map\n\n" << std::endl;
        for (size_t RL = 0; RL < layers_to_print_ATC.size(); RL++) {
            if (layers_to_print_ATC[RL].object_layer != NULL)
            {
                for (size_t R = 0; R < layers_to_print_ATC[RL].object_layer->regions().size(); R++) {
                    //if (layers_to_print_ATC[RL].object_layer->regions()[R]->slices.surfaces.size() != 0)
                    if (layers_to_print_ATC[RL].object_layer->regions()[R]->perimeters.entities.size() != 0)
                    {
                        //Layer* RL_layer = layers_to_print_ATC[RL].object_layer;
                        //LayerRegion& R_region = *RL_layer->regions()[R];
                        region_area = ATC_find_region_area(*layers_to_print_ATC[RL].object_layer->regions()[R]);
                        region_perimeter = ATC_find_region_perimiter(*layers_to_print_ATC[RL].object_layer->regions()[R]);
                        shared_perimeter = ATC_find_shared_perimiter_region(layers_to_print_ATC[RL], fff_print.get_object(0)->all_regions().size(), R);
                        printing_map_initial_UPD.append_node(
                            atc_map_number, // consecutive number
                            layers_to_print_ATC[RL].object_layer->print_z, // print_z
                            true, // object layer
                            false, // support layer
                            RL, // layer,
                            BL, // batch layer
                            R,  // region
                            region_area, // region_area
                            region_perimeter, // region_perimeter
                            shared_perimeter, // shared_perimeter
                            state, // node processed state
                            batch, // batch
                            false,
                            0 // intersection_self
                        );
                        atc_map_number += 1;
                    }
                }
                BL += 1;
            }
        }
```

```
float ATC_find_shared_perimiter_region(GCode::LayerToPrint layer_current, int number_of_colors, int region)
{
    // at the end we have to find a max shared perimeter among all color Expolygons
    std::vector<float> vect_shared_perimeters(number_of_colors * (number_of_colors - 1), 0.0);

    // region_current is EXPOLYGON which consists of POLYGONS
    //LayerRegion& region_current = layer_current->regions()[region];
    LayerRegion& region_current = *layer_current.object_layer->regions()[region];

    ExPolygons r_current_polygons = to_expolygons(region_current.slices.surfaces); // current

    //pick another color region (expolygon consists of polygons) from the same layer
    for (int color = 0; color < number_of_colors - 1; color++)
    {
        if (region != color)
        {
            LayerRegion& region_neighbour = *layer_current.object_layer->regions()[color];
            ExPolygons r_neighbour_polygons = to_expolygons(region_neighbour.slices.surfaces); // neighbour

            // unionize region_current and region_neighbour: concatenate two POLYGON vectors (EXPOLYGONS of two regions) into one
            ExPolygons two_regions;
            two_regions.reserve(r_current_polygons.size() + r_neighbour_polygons.size()); // preallocate memory
            two_regions.insert(two_regions.end(), r_current_polygons.begin(), r_current_polygons.end());
            two_regions.insert(two_regions.end(), r_neighbour_polygons.begin(), r_neighbour_polygons.end());
            ExPolygons region_union = union_ex(two_regions);

            // now we have to find length of intersection (Xint)
            // region_current perimeter = P1, region_neighbour perimeter = P2, region_union perimeter = P3
            // Xint = (P1 + P2 - P3)/2
            float region_union_perimeter = 0; // P3
            for (int polygon = 0; polygon < region_union.size() - 1; polygon++)
            {
                region_union_perimeter = region_union_perimeter + region_union[polygon].contour.length(); // P3
            }

            float region_current_perimeter = 0; // P1
            for (int polygon = 0; polygon < r_current_polygons.size() - 1; polygon++)
            {
                region_current_perimeter = region_current_perimeter + r_current_polygons[polygon].contour.length(); // P1
            }

            float region_neighbour_perimeter = 0; // P2
            if (r_neighbour_polygons.size() != 0)
            {
                for (int polygon = 0; polygon < r_neighbour_polygons.size() - 1; polygon++)
                {
                    region_neighbour_perimeter = region_neighbour_perimeter + r_neighbour_polygons[polygon].contour.length(); // P2
                }
            }

            // Xint = (P1 + P2 - P3)/2
            float shared_perimeter = (region_current_perimeter + region_neighbour_perimeter - region_union_perimeter) / 2; // Xint
            vect_shared_perimeters.push_back(shared_perimeter);
        }
    }


    float max_shared_perimeter = *std::max_element(vect_shared_perimeters.begin(), vect_shared_perimeters.end());

    return max_shared_perimeter;
}

```


```
double ATC_find_region_area(LayerRegion& region)
{
    ExPolygons region_expolygon = to_expolygons(region.slices.surfaces);
    double region_area = area(region_expolygon);
    return region_area;
}



double ATC_find_region_perimiter(LayerRegion& region)
{
    ExPolygons region_polygon = to_expolygons(region.slices.surfaces);
    //region_polygon[0].contour;
    double region_perimeter = 0;
    for (int i = 0; i < region_polygon.size()-1; i++)
    {
        region_perimeter = region_perimeter + region_polygon[i].contour.length();
    }
    //double region_perimiter = region_polygon[0].contour.length();
    return region_perimeter;
}
```