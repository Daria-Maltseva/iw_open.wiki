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
Предварительно создал копию ```events_meta.csv``` в формате ```.parquet``` с разбивкой по датам (переменная ```datum```), чтобы весило меньше и можно было быстро смотреть базовые штуки. 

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
# Описательные статистики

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
![image](https://github.com/Daria-Maltseva/iw_open/assets/137336595/2c94c3d7-b040-4750-8780-4fe6a7c70483)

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
![image](https://github.com/Daria-Maltseva/iw_open/assets/137336595/c0386b4a-0199-42aa-ab93-c7ae17b4b017)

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

# Темпоральные сетевые статистики

# Темпоральные центральности
