MongoAggregation
===============

luuk. 2015




* Class name: MongoAggregation
* Namespace: 





Properties
----------


### $model

    private \MongoRecord $model





* Visibility: **private**


### $aggregationPipeline

    private mixed $aggregationPipeline = array()





* Visibility: **private**


Methods
-------


### __construct

    mixed MongoAggregation::__construct(\MongoRecord $mongoRecord)





* Visibility: **public**


#### Arguments
* $mongoRecord **[MongoRecord](MongoRecord.md)**



### max

    mixed MongoAggregation::max(string $field)

Fetch max value.



* Visibility: **public**


#### Arguments
* $field **string**



### min

    mixed MongoAggregation::min(string $field)

Fetch min value



* Visibility: **public**


#### Arguments
* $field **string**



### avg

    mixed MongoAggregation::avg(string $field)

Fetch average value



* Visibility: **public**


#### Arguments
* $field **string**



### sum

    mixed MongoAggregation::sum(string $field)

Fetch sum of values



* Visibility: **public**


#### Arguments
* $field **string**



### group

    \MongoAggregation MongoAggregation::group(array $params)





* Visibility: **public**


#### Arguments
* $params **array**



### select

    \MongoAggregation MongoAggregation::select(array $params)

This is a $project operator in MongoDB



* Visibility: **public**


#### Arguments
* $params **array**



### match

    \MongoAggregation MongoAggregation::match(array $params)





* Visibility: **public**


#### Arguments
* $params **array**



### unwind

    \MongoAggregation MongoAggregation::unwind($expression)





* Visibility: **public**


#### Arguments
* $expression **mixed**



### sort

    \MongoAggregation MongoAggregation::sort(array $fields)





* Visibility: **public**


#### Arguments
* $fields **array**



### limit

    \MongoAggregation MongoAggregation::limit(integer $limit)





* Visibility: **public**


#### Arguments
* $limit **integer**



### aggregate

    array MongoAggregation::aggregate()

Собирает и отправляет запрос
Вызывать после чейнинга методов выборки, группировки и тд



* Visibility: **public**



