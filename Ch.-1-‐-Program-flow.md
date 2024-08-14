## General PrusaSlicer slicing pipeline

Below is a general PrusaSlicer slicing pipeline depending on the 3D printing technology used. The upgrade developed currently works with filament extrusion (FFF printer technology) in non-sequential mode.

![image](https://github.com/user-attachments/assets/50fa40d7-b4aa-48f9-bede-8453de3cfe2e)
![image](https://github.com/user-attachments/assets/58468709-7cff-4add-aa3c-fc15e7afe82c)
![image](https://github.com/user-attachments/assets/9c80cf63-eb6e-4589-8d1a-47fd66d013d1)

## Data flow within the slicing process in the libslic3r library

The source code of the slicer consists of several libraries (folders), the main one being **libslic3r**. This is where the main modifications occur. Some changes may also affect the _PrusaSlicer.cpp_ file located in the PrusaSlicer folder.

![image](https://github.com/user-attachments/assets/ca9dbbfd-7c23-4411-ac64-973bfd57a6e8)

**Data flow within the slicing process in the libslic3r library.** After loading the 3D model, a print object is generated, consisting of a set of result objects and support layers. This data is then used to create the material transition tower and the final g-code.

## Where to insert the layer batching algorithm?

It is possible to modify the usual multilayer mode of object fabrication by stepping over layers by manipulating the order of material regions. The proposed ITC upgrade is based on this feature and is implemented in the slicing program as shown below.

![image](https://github.com/user-attachments/assets/d23c2209-dfeb-494f-ba10-2389a689ebcc)

**Slicing pipeline of the developed PrusaSlicer**





