[MMU2S and soluble materials (PVA/BVOH)](https://help.prusa3d.com/article/mmu2s-and-soluble-materials-pva-bvoh_162860)

![image](https://github.com/apetsiuk/PrusaSlicer/assets/35607411/9291ffa0-af21-414f-8ea0-19c89ea616ac)

![image](https://github.com/apetsiuk/PrusaSlicer/assets/35607411/f71e4f77-47aa-46b9-9b2d-ee032b58a682)

![image](https://github.com/apetsiuk/PrusaSlicer/assets/35607411/ac42d422-cbea-418f-96bc-bd36e9605151)

![image](https://github.com/apetsiuk/PrusaSlicer/assets/35607411/7d0d97b3-77e7-46d7-bd75-58f951d5c165)

--------------------

![image](https://github.com/apetsiuk/PrusaSlicer/assets/35607411/ed1e3a85-7924-49d0-847c-3693ba8f6c4a)

![image](https://github.com/apetsiuk/PrusaSlicer/assets/35607411/0a7f0d65-eb59-4d15-9fd8-9300e725f976)

![image](https://github.com/apetsiuk/PrusaSlicer/assets/35607411/62f5b617-9ed3-48c5-a439-ffc41965873e)


```
double check_region_intersection(LayerRegion& a, LayerRegion& b)
{
    ExPolygons A_polygons = to_expolygons(a.slices.surfaces); // upper
    ExPolygons B_polygons = to_expolygons(b.slices.surfaces); // lower
    ExPolygons region_intersection = intersection_ex(A_polygons, B_polygons);

    double A_expolygon_area = area(A_polygons);
    double B_expolygon_area = area(B_polygons);
    double intersection_area = area(region_intersection);
    return intersection_area;
}

double ATC_find_region_area(LayerRegion& region)
{
    ExPolygons region_polygon = to_expolygons(region.slices.surfaces);
    double region_area = area(region_polygon);
    return region_area;
}



inline Polygons to_polygons(const SurfacesPtr &src)
{
    size_t num = 0;
    for (SurfacesPtr::const_iterator it = src.begin(); it != src.end(); ++it)
        num += (*it)->expolygon.holes.size() + 1;
    Polygons polygons;
    polygons.reserve(num);
    for (SurfacesPtr::const_iterator it = src.begin(); it != src.end(); ++it) {
        polygons.emplace_back((*it)->expolygon.contour);
        for (Polygons::const_iterator ith = (*it)->expolygon.holes.begin(); ith != (*it)->expolygon.holes.end(); ++ith)
            polygons.emplace_back(*ith);
    }
    return polygons;
}

inline ExPolygons to_expolygons(const Surfaces &src)
{
    ExPolygons expolygons;
    expolygons.reserve(src.size());
    for (Surfaces::const_iterator it = src.begin(); it != src.end(); ++it)
        expolygons.emplace_back(it->expolygon);
    return expolygons;
}





Slic3r::ExPolygons union_ex(const Slic3r::ExPolygons &subject)
    { return PolyTreeToExPolygons(clipper_do_polytree(ClipperLib::ctUnion, ClipperUtils::ExPolygonsProvider(subject), ClipperUtils::EmptyPathsProvider(), ClipperLib::pftNonZero)); }
Slic3r::ExPolygons union_ex(const Slic3r::Surfaces &subject)
    { return PolyTreeToExPolygons(clipper_do_polytree(ClipperLib::ctUnion, ClipperUtils::SurfacesProvider(subject), ClipperUtils::EmptyPathsProvider(), ClipperLib::pftNonZero)); }




using ExPolygons = std::vector<ExPolygon>;





double ATC_find_region_perimiter(LayerRegion& region)
{
    ExPolygons region_polygon = to_expolygons(region.slices.surfaces);
    //region_polygon[0].contour;
    double region_perimiter = region_polygon[0].contour.length();
    return region_perimiter;
}
```


# Code

```
if (support_dontcare || interface_dontcare) {
                                // Some support will be printed with "don't care" material, preferably non-soluble.
                                // Is the current extruder assigned a soluble filament?
                                unsigned int dontcare_extruder = current_extruder_idx;
                                if (fff_print.config().filament_soluble.get_at(dontcare_extruder)) {
                                    // The last extruder printed on the previous layer extrudes soluble filament.
                                    // Try to find a non-soluble extruder on the same layer.
                                    
                                    for (unsigned int extruder_id : layer_tools.extruders)
                                        if (!fff_print.config().filament_soluble.get_at(extruder_id)) {
                                            dontcare_extruder = extruder_id;
                                            break;
                                        }
                                        
                                    ;
                                }
                                if (support_dontcare)
                                    support_extruder = dontcare_extruder;
                                if (interface_dontcare)
                                    interface_extruder = dontcare_extruder;
                            }
```



![image](https://github.com/apetsiuk/PrusaSlicer/assets/35607411/db755e40-d21c-4895-b6bb-7dc5e53338d3)

![image](https://github.com/apetsiuk/PrusaSlicer/assets/35607411/203c3b2f-5b71-4ed4-beb7-c2d99a92ccf8)

---

![image](https://github.com/apetsiuk/PrusaSlicer/assets/35607411/e1ddbfe8-43cf-426f-b286-ac5799ba19a6)

![image](https://github.com/apetsiuk/PrusaSlicer/assets/35607411/a0d92dc7-299b-49ea-b8ea-74c741c87167)

![image](https://github.com/apetsiuk/PrusaSlicer/assets/35607411/e2e4b09a-40c5-4526-a69f-ccb87022fc1b)


---

![image](https://github.com/apetsiuk/PrusaSlicer/assets/35607411/44c8d562-3e9b-4013-a0fe-038839940919)

![image](https://github.com/apetsiuk/PrusaSlicer/assets/35607411/1cd107fc-05f9-412d-aea9-2b1c6dd69e9c)

![image](https://github.com/apetsiuk/PrusaSlicer/assets/35607411/19b5c8c3-0af6-4f62-8d72-05bf580c6ada)

----
---
---

![image](https://github.com/apetsiuk/PrusaSlicer/assets/35607411/92be63c7-9069-4ec1-8aa9-5fe73da2e4a7)

![image](https://github.com/apetsiuk/PrusaSlicer/assets/35607411/feaf4306-ba44-4487-a470-2d7ab60c6bb3)

![image](https://github.com/apetsiuk/PrusaSlicer/assets/35607411/d9f85327-e169-48d1-9f14-c7a2a43e2869)

![image](https://github.com/apetsiuk/PrusaSlicer/assets/35607411/c11ce94a-7838-4d73-a95c-9290a521d1b5)

![image](https://github.com/apetsiuk/PrusaSlicer/assets/35607411/0cf4fc22-98d5-4d8b-af98-d640683b3315)

![image](https://github.com/apetsiuk/PrusaSlicer/assets/35607411/03ac0023-d662-41a1-af72-ad32513b6cb0)

![image](https://github.com/apetsiuk/PrusaSlicer/assets/35607411/16c2d2ed-018e-4e26-85dc-3b397ae92c38)

![image](https://github.com/apetsiuk/PrusaSlicer/assets/35607411/cd48311b-3478-44a3-be1c-44f08cb90993)

![image](https://github.com/apetsiuk/PrusaSlicer/assets/35607411/85a06abb-c1ee-475a-9dac-22251f24395c)



![image](https://github.com/apetsiuk/PrusaSlicer/assets/35607411/fa09bd19-1ae6-4200-b5d8-f856abe0d0b0)

![image](https://github.com/apetsiuk/PrusaSlicer/assets/35607411/34c1134d-eae8-4c9f-a4a1-75b47f6655ea)


