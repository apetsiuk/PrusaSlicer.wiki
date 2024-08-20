We can create a dependency graph for further optimization based on the data generated in the CSV table.

![image](https://github.com/user-attachments/assets/a3bb988b-7ec0-4a95-955b-019c184e6123)

Representing the print order (printing map) as a graph allows us to vary optimization methods to achieve better results by minimizing the number of tool changes. We can then run the optimization in a loop, starting with different color regions, and see the distribution of tool changes.

![image](https://github.com/user-attachments/assets/185b13f9-de7f-45e1-8d34-d1a735818cdb)

This allows the part to be manufactured in multiple different ways:

![image](https://github.com/user-attachments/assets/95b93046-8cd1-4eb9-8437-530b59959900)

