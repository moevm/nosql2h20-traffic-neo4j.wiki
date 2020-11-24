# Neo4j model
![](https://github.com/moevm/nosql2h20-traffic-neo4j/blob/master/source/Neo4j-Building.svg)
![](https://github.com/moevm/nosql2h20-traffic-neo4j/blob/master/source/Neo4j-Way.svg)
## Node Labels
> ### Building
> Property Keys:
> * id [Integer **4Bytes**]: id узла
> * street [String **25*2Bytes**]: название улицы
> * housenumber [String **10*2Bytes**]: номер дома
> * lat [Float **8Bytes**]: широта
> * lon [Float **8bytes**]: долгота
> 
> чистый объем: **90Bytes**

> ### WayNode
> Property Keys:
> * id [Integer **4Bytes**]: id узла
> * lat [Float **8Bytes**]: широта
> * lon [Float **8Bytes**]: долгота
> 
> чистый объем: **20Bytes**

## Relationship Types
> ### Way
> Property Keys:
> * id [Integer **4Bytes**]: id отношения
> * street [String **25*2Bytes**]: название улицы
> * distance [Float **8Bytes**]: длина участка пути в метрах
> 
> чистый объем: **37Bytes**

## Оценка удельного объема информации, хранимой в модели
Оценить объем базы данных проблематично, в связи с тем, что количество узлов, образующих дороги на карте сильно отличаются для отдельных дорог. И к тому же число домов на отдельной улице так же нечетко зависит от ее длины.

Пусть _N_ - число узлов WayNode, _B_ - число узлов Building и _W_ - число отношений Way.

Тогда чистый объем базы данных будет иметь вид:

20 _N_ + 90 _B_ + 37 _W_

Пусть в грооде _L_ улиц и все они с двусторонним движением. На каждой улице расположено по 30 зданий, и на кадой улице на карте нанесено по 40 точек. Тогда имеем _N_ = 40 _L_, _B_ = 30 _L_, _W_ = 78 _L_, и конечная формула объема базы данных будет иметь вид:

800 _L_ + 2700 _L_ + 2886 _L_ = 6386 _L_

Избыточность в данной бд отсутствует в виду использования графовой бд и картографических данных, которые и являются графом.

***

# MongoDB model
![](https://github.com/moevm/nosql2h20-traffic-neo4j/blob/master/source/SQL-Mongo.svg)
## Collections
> ### Buildings
> Attributes:
> * id [ObjectID **12Bytes**]: id узла
> * street [String **25*2Bytes**]: название улицы
> * housenumber [String **10*2Bytes**]: номер дома
> * lat [Numbers **8Bytes**]: широта
> * lon [Numbers **8bytes**]: долгота
> 
> чистый объем: **98Bytes**
> 
> фактический объем: **98Bytes**

> ### Relation
> Attributes:
> * id [ObjectID **12Bytes**]: id отношения
> * name [String **25*2Bytes**]: название улицы
> * ways [Array[ObjectID] **l1*12Bytes**]: id коллекций Way, которые образуют отношение улицы, l1 - длина массива
> 
> чистый объем: **62Bytes**
> 
> фактический объем: **12l1+62Bytes**

> ### Way
> Attributes:
> * id [ObjectID **12Bytes**]: id дороги
> * nodes [Array[ObjectID] **l2*12Bytes**]: id коллекций Node, которые входят в данный участок дороги, l2 - длина массива
> 
> чистый объем: **12**
> 
> фактический объем: **12l2+12Bytes**

> ### Node
> Attributes:
> * id [ObjectID **12Bytes**]: id узла
> * ways [Array[ObjectID] **length*12Bytes**]: id коллекций Way, в которые входит данный узел, l3 - длина массива
> * lat [Numbers **8Bytes**]: широта
> * lon [Numbers **8bytes**]: долгота
> 
> чистый объем: **28Bytes**
> 
> фактический объем: **12l3+28Bytes**

## Оценка удельного объема информации, хранимой в модели

Пусть _B_ - число записей Buildings, _R_ - число записей Relation, _W_ - число записей Way и _N_ - число записей Nodes.

Тогда чистый объем базы данных будет иметь вид:

98 _B_ + 62 _R_ + 12 _W_ + 28 _N_

А фактический объем будет иметь вид:

98 _B_ + (12 _l1_ + 62) _R_ + (12 _l2_ + 12) _W_ + (12 _l3_ + 28) _N_

Избыточность в этом случае равна (98 _B_ + (12 _l1_ + 62) _R_ + (12 _l2_ + 12Bytes) _W_ + (12 _l3_ + 28) _N_)/(98 _B_ + 62 _R_ + 12 _W_ + 28 _N_)

Пусть в горооде также _L_ улиц и все они с двусторонним движением, и на каждой улице по 40 зданий. Каждая улица состоит из 10 участков, на каждый из которых приходится по 5 узлов. И так как все дороги двунаправленные, то каждый узел может состоять в 2 или намного реже 4 участках дороги, поэтому положим _l3_ = 2.1. пусть также каждый участок Way состоит из 5 узлов Node, т.е. _l2_ = 5. Тогда имеем следующие формулы для чистого и фактического объема и изботочность данных:

3920 _L_ + 62 _L_ + 120 _L_ + 1148 _L_ = 5250 _L_

3920 _L_ + 182 _L_ + 720 _L_ + 2181 _L_ = 7003 _L_

7003 _L_ / 5250 _L_ = 1.333

Основной составляющей избыточность является переменная l3. Если в графовой бд мы можем узнать о принадлежности узла Node к улицам, мы можем посмотреть входящие и выходящие ребра(отношения узла), то в данном случае мы вынуждены хранить лишние, но необходимые данные.

***

# SQL model
Схематически бд на SQL не отличается от бд на MongoDB
## Entities
> ### Buildings
> Attributes:
> * id [Integer **4Bytes**]: id узла
> * street [String **25*2Bytes**]: название улицы
> * housenumber [String **10*2Bytes**]: номер дома
> * lat [Float **8Bytes**]: широта
> * lon [Float **8bytes**]: долгота
> 
> чистый объем: **90Bytes**
> 
> фактический объем: **90Bytes**

> ### Relation
> Attributes:
> * id [Integer **4Bytes**]: id отношения
> * name [String **25*2Bytes**]: название улицы
> * ways [Integer[] **l1*4Bytes**]: id коллекций Way, которые образуют отношение улицы, l1 - длина массива
> 
> чистый объем: **54Bytes**
> 
> фактический объем: **4l1+54Bytes**

> ### Way
> Attributes:
> * id [Integer **4Bytes**]: id дороги
> * nodes [Integer[] **l2*4Bytes**]: id коллекций Node, которые входят в данный участок дороги, l2 - длина массива
> 
> чистый объем: **4**
> 
> фактический объем: **4l2+4Bytes**

> ### Node
> Attributes:
> * id [Integer **4Bytes**]: id узла
> * ways [Integer[] **length*4Bytes**]: id коллекций Way, в которые входит данный узел, l3 - длина массива
> * lat [Float **8Bytes**]: широта
> * lon [Float **8bytes**]: долгота
> 
> чистый объем: **20Bytes**
> 
> фактический объем: **4l3+20Bytes**

## Оценка удельного объема информации, хранимой в модели

Пусть _B_ - число записей Buildings, _R_ - число записей Relation, _W_ - число записей Way и _N_ - число записей Nodes.

Тогда чистый объем базы данных будет иметь вид:

90 _B_ + 54 _R_ + 4 _W_ + 20 _N_

А фактический объем будет иметь вид:

90 _B_ + (4l1+54) _R_ + (4l2+4) _W_ + (4l3+20) _N_

Избыточность в этом случае равна (90 _B_ + (4l1+54) _R_ + (4l2+4) _W_ + (4l3+20) _N_)/(90 _B_ + 54 _R_ + 4 _W_ + 20 _N_)

Используем допущения из этого пункта MongoDB модели и полуим формулы:

3600 _L_ + 54 _L_ + 40 _L_ + 820 _L_ = 4514 _L_

3600 _L_ + 94 _L_ + 250 _L_ + 1164 _L_ = 5108 _L_

5108 _L_ / 4514 _L_ = 1.13

Как и MongoDB модели основной составляющей избыточность является переменная l3.

***
# Запросы
1. Поиск здания по его адресу

* Neo4j

```
MATCH (b:Building)
WHERE b.street=STREET_NAME and b.housenumber=HOUSENUMBER
RETURN b
```

* MongoDB

```
db.Buildings.find({street: STREET_NAME, housenumber: HOUSENUMBER});
```

* SQL

```
SELECT * FROM Buildings
WHERE Buildings.street = STREET_NAME AND Buildings.housenumber = HOUSENUMBER
```

2. Поиск ближайшего узла дороги к заданным координатам

* Neo4j

```
match (n:WayNode)
where lat-0.002 <= n.lat and n.lat <= lat+0.002 and
      lon-0.002 <= n.lon and n.lon <= lon+0.002
WITH n, distance(point({latitude:n.lat, longitude:n.lon}), point({latitude: lat, longitude: lon})) as dist
ORDER BY dist ASC
RETURN n limit 1
```

* MongoDB

для MongoDB мы не нашли способа сортировки документов не по значениям ключей, а по вычисляемому выражению, поэтому представлен пример, который возвращает все узлы, которые попадают в заданную область.
```
db.Nodes.find({
    lon: {
        '$gt': lon-0.002,
        '$lt': lon+0.002
    },
    lat: {
        '$gt': lat-0.002,
        '$lt': lat+0.002
    }
})
```

* SQL

```
SELECT *, sqrt(power(Nodes.lat - lat, 2)+power(Nodes.lon - lon, 2)) AS dist FROM Nodes
WHERE (Nodes.lon > lon-0.002) AND (Nodes.lon < lon+0.002) AND
      (Nodes.lat > lat-0.002) AND (Nodes.lat < lat+0.002)
ORDER BY dist
LIMIT 1
```

3. Поиск заданного числа кратчайших путей между двумя узлами

Так как Neo4j - графовая СУБД, в ней присутствуют встроенные функции поиска путей в графе. Поэтому данный запрос будет представлен только для данной БД.

* Neo4j

```
MATCH (s:WayNode {id: id0}),
      (f:WayNode {id: id1})
CALL gds.alpha.kShortestPaths.stream({
    startNode: s,
    endNode: f,
    k: K,
    path: true,
    relationshipWeightProperty: 'distance',
    nodeProjection: 'WayNode',
    relationshipProjection: {
        Way: {
            type: 'Way',
            properties: 'distance'
        }
    }
})
YIELD nodeIds, costs
RETURN gds.util.asNodes(nodeIds) AS nodes,
       reduce(acc = 0.0, cost in costs | acc + cost) AS distance
```

***
# Сравнение

Сравнивая 3 полученные модели, можно сделать следующие выводы:
* схема модели Neo4j оказалась оптимальной для данного типа задач

* запросы на MongoDB получились самыми короткими, но запросы на SQL и Neo4j более гибкие и на этих СУБД можно писать более сложные запросы

* БД на Neo4j предоставляет больший набор инструментов для работы с графами, в частности с дорожными картами