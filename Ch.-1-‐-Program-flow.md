The source code of the slicer consists of several libraries (folders), the main one being **libslic3r**. This is where the main modifications occur. Some changes may also affect the _PrusaSlicer.cpp_ file located in the PrusaSlicer folder.

![image](https://github.com/user-attachments/assets/ca9dbbfd-7c23-4411-ac64-973bfd57a6e8)

**Data flow within the slicing process in the libslic3r library.** After loading the 3D model, a print object is generated, consisting of a set of result objects and support layers. This data is then used to create the material transition tower and the final g-code.

![image](https://github.com/user-attachments/assets/d23c2209-dfeb-494f-ba10-2389a689ebcc)
