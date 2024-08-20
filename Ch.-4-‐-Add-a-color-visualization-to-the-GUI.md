To better understand the internal slicing process, it may be helpful to visualize several g-code parameters, as shown in the figure below.

![image](https://github.com/user-attachments/assets/ebaf10bb-9f18-4209-8f46-a47bf8861472)

The following files require modifications:

- /src/libslic3r/GCode.cpp
- /src/libslic3r/GCode/GCodeProcessor.hpp
- /src/libslic3r/GCode/GCodeProcessor.cpp
- /src/slic3r/GUI/GCodeViewer.hpp
- /src/slic3r/GUI/GCodeViewer.cpp

![image](https://github.com/user-attachments/assets/7f62f924-adef-4021-b749-1a22dc4b4014)

Relevant commits: 
- Layer batching visualization [```e7b12c8```](https://github.com/apetsiuk/PrusaSlicer/commit/e7b12c8b0059452cd25e4a4d658c029941f91439), [```d125844```](https://github.com/apetsiuk/PrusaSlicer/commit/d12584435d8437cf040ceaf89e82cae82deb080f), [```e7602b3```](https://github.com/apetsiuk/PrusaSlicer/commit/e7602b3d3ca22e26efc4d1fbe25c81fdf9897b46), [```a0b8a6c```](https://github.com/apetsiuk/PrusaSlicer/commit/a0b8a6c512cec723d7d3781c1f85241ec9885532)
- Critical region intersections slider [```22fae5d```](https://github.com/apetsiuk/PrusaSlicer/commit/22fae5d67a23c5dc3e4949512fff688b120f8fec), [```9d7d123```](https://github.com/apetsiuk/PrusaSlicer/commit/9d7d123d612a306b2a6a01ae08cdaccb33ebdfe3)