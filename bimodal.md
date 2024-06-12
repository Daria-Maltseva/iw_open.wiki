# Сеть User-FactIDSource

Бимодальная сеть по участникам строится из файла `event_meta.csv` (колонки `sender_user_id`, `receiver_user_id`, `factIDSource`). Мы получаем сеть, в которой связываем участников и события, назовем ее `UF` (user-fact). Размер сети: 439,538 (события), 559 (участники). 

Здесь нас интересуют участники, связанные вместе событиями.

Для того, чтобы получить одномодальную проекцию сети, перемножим двумодальную сеть `UF` и `FU` (транспонированная сеть), `UU = UF x FU`. Далее сохраним все значения с главной диагонали в отдельный вектор и удалим их в матрице смежности.  

```
# Preparing the dataset
user_fact <- event_meta %>% select(1,2,5) %>% 
  pivot_longer(cols = c(sender_user_id, receiver_user_id),
               names_to = "type",
               values_to = "id") %>% 
  select(-type) %>% 
  distinct() %>% na.omit()

# Convert the data frame to a directed graph
user_fact_graph <- graph_from_data_frame(user_fact)
V(user_fact_graph)$type <- bipartite_mapping(user_fact_graph)$type
bipartite_matrix <- as_incidence_matrix(user_fact_graph)
users <- t(bipartite_matrix) %*% bipartite_matrix

# Extracting loops
loops_users <- diag(users)

# Deleting values from the main diagonal
diag(users) <- 0
```

Создадим нашу одномодальную сеть `UU` (участников, связанных событиями). Это взвешенная сеть, имеющая 559 вершин и 76,188 ребер. Идея дальше - посмотреть Jaccard distance и выявить наиболее схожих участников по нормированной сети. 

Note: удаление ребер по line-cut не дало ничего существенного, т.к. сеть сильно связанная (плотность 0.488).

```
# Constructing the network
users_overlap <- graph_from_adjacency_matrix(users, 
                                        mode = "undirected", 
                                        weighted = TRUE)
```

# Сеть FactIDSource-Protocluster

Бимодальная сеть по событиям и протокластерам строится из файла `protoclusters.csv`. Мы получаем сеть, в которой связываем события и так называемые протокластеры, назовем ее `FP` (fact-protocluster). Поскольку нас интересуют не все протокластеры, а только те из них, которые встречаются в `event_meta.csv` (колонка `factIDSource`), выберем только такие наблюдения и построим граф:

```
proto_ID <- protoclusters[protoclusters$factIDSource %in% unique(event_meta$factIDSource),]
fp_graph <- graph_from_data_frame(proto_ID)
V(fp_graph)$type <- bipartite_mapping(fp_graph)$type
```

В получившемся графе 158,611 (событий) 7,953 (протокластеров), всего - 166,564 вершин. При этом оказалось, что у некоторых фактов нет информации о протокластерах, и таких событий достаточно много. Протокластер определен лишь для 158,611 из 439,538 (36,1% наблюдений). Сконцентрируемся только на тех узлах, где такие протокластеры определены. 


__Идея: перейти от сети `FP` (fact-protocluster) и `UF` (user-fact) к сети user-protocluster, путем перемножения сетей.__

Для этого оставим лишь тех участников, где такой протокластер определен. Для этого отфильтруем наш edgelist `user_fact`, оставив только те наблюдения в колонке `factIDSource`, которые встречаются в датасете `proto_ID`, в основе которого бимодальная сеть по событиям и протокластерам `FP`. Назовем получившуюся сеть `UF_n`.
```
# Creating the new version of UF network
user_fact_new <- user_fact[user_fact$factIDSource %in% proto_ID$factIDSource,]
colSums(is.na(user_fact_new))

# Creating the network
uf_graph <- graph_from_data_frame(user_fact_new)
V(uf_graph)$type <- bipartite_mapping(uf_graph)$type
```

Получившаяся сеть `UF_n` имеет 159,122 вершин (511 пользователей и 158,611 событий) и 644,404 ребер. Количество пользователей уменьшилось с 559 до 511, количество событий - с 439,538 до 158,611. Получившаяся трансформация открывает нам возможность для перехода к сети User-Protocluster, поэтому мы продолжим работу только с созданной сетью `UF_n` и `FP`.

_Перемножение сетей занимает достаточно большое количество времени в `R`, поэтому было решено на этом этапе перейти в `Pajek`._

# Сеть User-Protocluster

`UP = UF_n x FP`

```
==============================================================================
Info on 2-Mode Network 4. Multiplying N3 * N1 [2-Mode] (8464)
==============================================================================
2-Mode Network.
Number of vertices (n): 8464
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0          71246
Number of lines with value#1              0         251810
----------------------------------------------------------
Total number of lines                     0         323056
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=511, Cols=7953
Density [2-Mode] = 0.07949246
Average Degree = 76.33648393
```
Получившаяся бимодальная сеть представляет собой связи между участниками и протокластерами событий. 

Перемножив `UP` на транспонированную сеть `PU`, мы получим одномодальную сеть `UU = UP x PU`. Точно так же мы получим сеть протокластеров `PP = PU x UP`. 

Информация про сеть `UU` представлена ниже. Важно сказать, что это взвешенная сеть с крайне высокой плотностью (0.956), что типично для одномодальных проекций.
```
==============================================================================
7. Multiplying N4 * N5 [1-Mode] (511)
==============================================================================
Number of vertices (n): 511
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1           1355              0
Number of lines with value#1         248238              0
----------------------------------------------------------
Total number of lines                249593              0
----------------------------------------------------------
Number of loops                         511              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density [loops allowed] = 0.95585188
Density [no loops allowed] = 0.95576532
Average Degree = 976.88062622
```

Для того, чтобы посмотреть на ключевых участников такой сети, воспользуемся функцией

_Network> Create Partition> Islands> Generate Network with Islands_

Информация про сеть PP:
```
==============================================================================
6. Multiplying N5 * N4 [1-Mode] (7953)
==============================================================================
Number of vertices (n): 7953
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1        1558150              0
Number of lines with value#1       44524515              0
----------------------------------------------------------
Total number of lines              46082665              0
----------------------------------------------------------
Number of loops                        7953              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density [loops allowed] = 0.72857728
Density [no loops allowed] = 0.72854314
Average Degree = 11588.75015717
```


