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
>
> фактический объем: **394Bytes**

> ### WayNode
> Property Keys:
> * id [Integer **4Bytes**]: id узла
> * lat [Float **8Bytes**]: широта
> * lon [Float **8Bytes**]: долгота
> 
> чистый объем: **20Bytes**
> 
> фактический объем: **138Bytes**

## Relationship Types
> ### Way
> Property Keys:
> * id [Integer **4Bytes**]: id отношения
> * street [String **25*2Bytes**]: название улицы
> * distance [Float **8Bytes**]: длина участка пути в метрах
> 
> чистый объем: **37Bytes**
> 
> фактический объем: **225Bytes**

## Оценка удельного объема информации, хранимой в модели
Оценить объем базы данных проблематично, в связи с тем, что количество узлов, образующих дороги на карте сильно отличаются для отдельных дорог. И к тому же число домов на отдельной улице так же нечетко зависит от ее длины.
Предположим, что существуют отношение числа отношений Way к числу узлов WayNode _K_ и отношение числа узлов Building к числу узлов WayNode _M_. Предположим что эти отношения сохраняются при любых условиях.

Пусть N - число узлов WayNode, _M_ N - число узлов Building и _K_ N - число отношений Way.

Тогда чистый объем базы данных будет иметь вид:

90 _M_ N + 20N + 37 _K_ N ≈ (90 _M_ + 37 _K_ + 20)N

Ну и фактический объем булет иметь вид:

394 _M_ N + 138N + 225 _K_ N ≈ (394 _M_ + 138 _K_ + 225)N

Тогда избыточность модели получается: (394 _M_ + 138 _K_ + 225)/(90 _M_ + 37 _K_ + 20).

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
> фактический объем: ?

> ### Relation
> Attributes:
> * id [ObjectID **12Bytes**]: id отношения
> * name [String **25*2Bytes**]: название улицы
> * ways [Array[ObjectID] **length*12Bytes**]: id коллекций Way, которые образуют отношение улицы
> 
> чистый объем: **12*k+37Bytes**
> 
> фактический объем: ?

> ### Way
> Attributes:
> * id [ObjectID **12Bytes**]: id дороги
> * nodes [Array[ObjectID] **length*12Bytes**]: id коллекций Node, которые входят в данный участок дороги
> 
> чистый объем: **12 * (k+1)Bytes**
> 
> фактический объем: ?

> ### Node
> Attributes:
> * id [ObjectID **12Bytes**]: id узла
> * ways [Array[ObjectID] **length*12Bytes**]: id коллекций Way, в которые входит данный узел
> * lat [Numbers **8Bytes**]: широта
> * lon [Numbers **8bytes**]: долгота
> 
> чистый объем: **12*k+28Bytes**
> 
> фактический объем: ?
