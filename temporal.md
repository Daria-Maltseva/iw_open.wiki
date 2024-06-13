# Подготовка данных
Использованные библиотеки
```
library(arrow)
library(tsna)
library(ndtv)
library(networkDynamic)
library(tidyverse)
library(rio)
library(texreg)
library(htmltools)
library(purrr)
library(kableExtra)
```
Предварительно создал копию ```events_meta.csv``` в формате ```.parquet``` с разбивкой по датам (переменная ```datum```), чтобы весило меньше и можно было быстро смотреть базовые штуки. Вот код для этого:
```
dataset_path <- file.path("E:/Users/Artem/Desktop/iw", "daily_data")

df %>%
  mutate(full_time_int = as_datetime(factDateTime)) %>%
  mutate(hour_int = hour(full_time_int), day_int = day(full_time_int), 
         week_int = week(full_time_int), 
         month_int = month(full_time_int), datum = as_date(full_time_int)) %>%
  group_by(datum) %>%
  write_dataset(dataset_path, format = "parquet")

list.files(dataset_path, recursive = TRUE)
```

Вот так осуществляется подключение к этим данным (62 файла):
```
dataset_path <- file.path("E:/Users/Artem/Desktop/iw", "daily_data")
df <- open_dataset(dataset_path, schema = schema(sender_user_id = double(),
                                                 receiver_user_id = double(),
                                                 violationExists = int32(),
                                                 violationType = string(),
                                                 factIDSource = int32(),
                                                 factType = string(),
                                                 factDateTime = string(),
                                                 full_time_int = timestamp(unit = "ns", timezone = "UTC"),
                                                 hour_int = int32(),
                                                 day_int = int32(),
                                                 week_int = int32(),
                                                 month_int = int32(),
                                                 datum = string()))
```
# Саммари

measure | count
-- | --
Senders (unique n) | 487
Receivers (unique n) | 554
Arcs (n rows) | 1125552
Total violation arcs | 13357
Low violation arcs | 3461
Medium violation arcs | 6957
High violation arcs | 2939
Non-violation arcs | 1112195
Unique factID's | 439538

# Общие тренды
## Что с активностью?
```
df %>%
  group_by(datum) %>%
  summarize(actions = n()) %>%
  arrange(datum) %>%
  collect() %>%
  ggplot(aes(as.Date(datum), actions)) +
  geom_line() +
  scale_x_date(date_breaks = "1 week", minor_breaks = "1 day", date_labels = "%a %d.%m") +
  labs(x = "Date", y = "Count", title = "Активность за все время") +
  theme(axis.text.x = element_text(angle=25))
```
![График 1](https://github.com/Daria-Maltseva/iw_open/assets/137336595/2c94c3d7-b040-4750-8780-4fe6a7c70483)

Основная активность наблюдается в начале каждой недели, в выходные активности практически нет. Также обращает на себя внимание просадки, которые наблюдаются по вторникам (такое встречается до начала августа) и средам (после начала августа). Наибольшая активность наблюдалась в конце июля.

## Что с нарушениями?
```
df %>%
  group_by(datum, violationType) %>%
  filter(violationType != "No") %>%
  summarize(viol = n()) %>%
  arrange(datum) %>%
  collect() %>%
  ggplot(aes(as.Date(datum), viol, fill = factor(violationType, levels = c("High", "Medium", "Low")))) +
  geom_area() +
  scale_fill_brewer("Type of violation", palette = "YlOrRd", direction = -1) +
  scale_x_date(date_breaks = "1 week", minor_breaks = "1 day", date_labels = "%a %d.%m") +
  labs(fill = "", x = "Date", y = "Count") +
  theme(axis.text.x = element_text(angle=25))
```
![График 2](https://github.com/Daria-Maltseva/iw_open/assets/137336595/c0386b4a-0199-42aa-ab93-c7ae17b4b017)

Основная масса нарушений является "средней". Общий паттерн уровня нарушений примерно совпадает с паттерном активности, но есть существенные отличия. Например, если в течение первой недели общая активность имеет пик в понедельнике и дальше существенно спадает, то нарушения имеют дополнительные пики в среду-пятницу. Также обращает на себя внимание наличие нарушений в субботу-воскресенье 15-16 июля, когда общая активность была почти нулевой. Нарушения по выходным это в целом заметное явление. Например, два пика сб-вс 5-6 и 19-20 августа. Дополнительно отметим, что динамика нарушений существенно отличается в июле и августе. 

## Когда в течение суток происходят нарушения?
```
df %>%
  filter(violationExists == 1) %>%
  group_by(hour_int) %>%
  count(violationType) %>%
  arrange(hour_int) %>%
  collect() %>%
  ggplot(aes(hour_int,n, fill = factor(violationType, levels = c("High", "Medium", "Low")))) +
  geom_area() +
  scale_fill_brewer("Type of violation", palette = "YlOrRd", direction = -1) +
  scale_x_binned(n.breaks = 20) +
  theme(legend.title = element_blank())
```
![image](https://github.com/Daria-Maltseva/iw_open/assets/137336595/fa76b6aa-6f45-45fe-93f8-96c1870a40f8)

В основном нарушения происходят с утра, прерываются на "обед" в 14 часов и продолжаются с 15 до 17. После 17 идут на спад.

## Где происходит коммуникация и нарушения?
violationType | factType | n
-- | -- | --
No | email | 1109346
Medium | email | 6948
Low | email | 3461
High | email | 2939
No | im_telegram | 2846
Medium | im_telegram | 9
No | im_whatsapp | 3

Большая часть коммуникации (и нарушений) происходит по почте. В мессенджерах нарушений практически нет.

# Построение сетей
Для построения темпоральных сетей используется пакет ```networkDynamic```. Поскольку ребер очень много, мы (пока что) ограничились лишь теми, которые были отмечены как нарушение. Суть процесса - строятся 1) базовая взвешенная сеть ребер-нарушений ```base_viol_network```, в которой присутствуют все ребра за все время (вес - количество связей между индивидами); 2) "снимки" сети в каждую конкретную дату (те же самые данные что и в графике 2), которые комбинируются с ```base_viol_network``` в динамическую сеть ```dyn_net```. Ниже соответствующие саммари:
```
> base_viol_network
 Network attributes:
  vertices = 774 
  directed = TRUE 
  hyper = FALSE 
  loops = FALSE 
  multiple = FALSE 
  bipartite = FALSE 
  total edges= 1148 
    missing edges= 0 
    non-missing edges= 1148 

 Vertex attribute names: 
    dep_id vertex.names 

 Edge attribute names:
    na weight
```
```
> dyn_net
NetworkDynamic properties:
  distinct change times: 57 
  maximal time range: 0 until  56 

 Dynamic (TEA) attributes:
  Edge TEAs:    weight.active 

Includes optional net.obs.period attribute:
 Network observation period info:
  Number of observation spells: 1 
  Maximal time range observed: 0 until 56 
  Temporal mode: discrete 
  Time unit: step 
  Suggested time increment: 1 

 Network attributes:
  vertices = 774 
  directed = TRUE 
  hyper = FALSE 
  loops = FALSE 
  multiple = FALSE 
  bipartite = FALSE 
  vertex.pid = vertex.names 
  net.obs.period: (not shown)
  total edges= 1148 
    missing edges= 0 
    non-missing edges= 1148 

 Vertex attribute names: 
    active dep_id vertex.names 

 Edge attribute names not shown

```
Продублируем также, какие конкретно даты попали в динамическую сеть нарушений:

date | arcs
-- | --
2023-07-02 | 12
2023-07-03 | 435
2023-07-04 | 200
2023-07-05 | 351
2023-07-07 | 344
2023-07-06 | 326
2023-07-09 | 11
2023-07-10 | 454
2023-07-11 | 230
2023-07-12 | 375
2023-07-14 | 272
2023-07-15 | 14
2023-07-13 | 300
2023-07-16 | 15
2023-07-18 | 505
2023-07-19 | 307
2023-07-17 | 394
2023-07-20 | 339
2023-07-21 | 264
2023-07-22 | 2
2023-07-23 | 9
2023-07-25 | 569
2023-07-24 | 528
2023-07-26 | 308
2023-07-27 | 237
2023-07-28 | 336
2023-07-29 | 4
2023-07-30 | 1
2023-08-01 | 180
2023-07-31 | 186
2023-08-02 | 190
2023-08-03 | 325
2023-08-04 | 280
2023-08-07 | 338
2023-08-08 | 257
2023-08-09 | 235
2023-08-10 | 202
2023-08-11 | 123
2023-08-13 | 6
2023-08-14 | 334
2023-08-15 | 331
2023-08-16 | 282
2023-08-17 | 234
2023-08-18 | 297
2023-08-20 | 11
2023-08-19 | 5
2023-08-21 | 372
2023-08-22 | 189
2023-08-23 | 280
2023-08-24 | 290
2023-08-25 | 100
2023-08-27 | 25
2023-08-28 | 291
2023-08-29 | 244
2023-08-30 | 418
2023-08-31 | 190

# (Темпоральные) сетевые статистики
Мы начали со сравнения описательных сетевых статистик между базовой сетью и ее снимками. Поскольку базовая сеть состоит из одного большого и множества малых (подчас единичных) компонентов, мы взяли за основу наибольший связный компонент базовой сети (см. график 4 ниже).

![График 4](https://github.com/Daria-Maltseva/iw_open/assets/137336595/0ca23ffd-6c2d-4cf9-8a8f-b534ba43193b)

```
Базовая сеть (главный компонент)
"Плотность: 0.013"
"Реципрокность: 0.236"
"Транзитивность: 0.204"
"Средний кратчайший путь (APL): 3.779"
```

Низкая плотность сети сочитается с такими же низкими реципрокностью и транзитивностью, а также достаточно высоким средним расстоянием кратчайшего пути (APL). Конкретные значения этих показателей говорят о том, что:
- из возможных реализовались лишь 1.3% связей
- В 23% диад связь реципрокна
- Лишь в 20% случаев триады становится транзитивными, т.е. нарушение распространяется на некоего третьего индивида, который по отдельности связан с двумя другими.

![image](https://github.com/Daria-Maltseva/iw_open/assets/137336595/37929777-f735-49a8-a518-51ac11e7e67f)
![image](https://github.com/Daria-Maltseva/iw_open/assets/137336595/4058c4f2-d0e7-44e6-b354-5c7fefd38cba)
![image](https://github.com/Daria-Maltseva/iw_open/assets/137336595/86a51b9b-4315-40e0-b863-50ca6d2c2852)

![image](https://github.com/Daria-Maltseva/iw_open/assets/137336595/8fee519d-947d-4189-b421-c43f59fb15bc)


# Темпоральные центральности
