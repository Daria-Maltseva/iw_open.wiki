# Блокмоделинг 
## Сеть отношений между департаментами 
Получена через shrinking сети `violations_all`: 
```
9. Depts (94)
==============================================================================
Multiple Relations Network.
Number of vertices (n): 94
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1             57              0
Number of lines with value#1            612              0
----------------------------------------------------------
Total number of lines                   669              0
----------------------------------------------------------
Number of loops                          60              0
Number of multiple lines                173              0
----------------------------------------------------------

Density [loops allowed] = 0.07571299
Average Degree = 14.23404255
```
### Переходим к блокмоделингу: 
```
Cluster> Create Complete Cluster  
Hierarchical Clustering
Creating Partition from Hierarchy
```
Разделение на группы 
```
==============================================================================
13. From Hierarchy H1 (94)
==============================================================================
Dimension: 94
The lowest value:  1
The highest value: 2

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1        70   74.4681        70   74.4681 #4
         2        24   25.5319        94  100.0000 #5
 ----------------------------------------------------------------
       Sum        94  100.0000
```
Получается такая дендрограмма и матрицы: 
![DeptDendro](https://github.com/user-attachments/assets/a95c9fa4-b969-490a-8bfb-395f0c051b72)
![DepMatrix](https://github.com/user-attachments/assets/52e8f5c7-5782-47d0-be94-ff5b5f1b9513)
![DepMatrix2](https://github.com/user-attachments/assets/b028fbe6-befe-41fe-b8e3-2bb26b117f1c)



