MongoDbCriteria
===============

luuk. 2015




* Class name: MongoDbCriteria
* Namespace: 
* Parent class: CApplicationComponent



Constants
----------


### GEO_TYPE_POINT

    const GEO_TYPE_POINT = 'Point'





### SORT_ASC

    const SORT_ASC = 1





### SORT_DESC

    const SORT_DESC = -1





### BSON_TYPE_DOUBLE

    const BSON_TYPE_DOUBLE = 1





### BSON_TYPE_STRING

    const BSON_TYPE_STRING = 2





### BSON_TYPE_OBJECT

    const BSON_TYPE_OBJECT = 3





### BSON_TYPE_ARRAY

    const BSON_TYPE_ARRAY = 4





### BSON_TYPE_BINARY

    const BSON_TYPE_BINARY = 5





### BSON_TYPE_UNDEFINED

    const BSON_TYPE_UNDEFINED = 6





### BSON_TYPE_OBJECT_ID

    const BSON_TYPE_OBJECT_ID = 7





### BSON_TYPE_BOOLEAN

    const BSON_TYPE_BOOLEAN = 8





### BSON_TYPE_DATE

    const BSON_TYPE_DATE = 9





### BSON_TYPE_NULL

    const BSON_TYPE_NULL = 10





### BSON_TYPE_REGEX

    const BSON_TYPE_REGEX = 11





### BSON_TYPE_JAVASCRIPT

    const BSON_TYPE_JAVASCRIPT = 13





### BSON_TYPE_SYMBOL

    const BSON_TYPE_SYMBOL = 14





### BSON_TYPE_JAVASCRIPT_WITH_SCOPE

    const BSON_TYPE_JAVASCRIPT_WITH_SCOPE = 15





### BSON_TYPE_INTEGER

    const BSON_TYPE_INTEGER = 16





### BSON_TYPE_TIMESTAMP

    const BSON_TYPE_TIMESTAMP = 17





### BSON_TYPE_LONG

    const BSON_TYPE_LONG = 18





### BSON_TYPE_MIN_KEY

    const BSON_TYPE_MIN_KEY = 255





### BSON_TYPE_MAX_KEY

    const BSON_TYPE_MAX_KEY = 127





Properties
----------


### $mongoOps

    private array $mongoOps = array('=' => '$eq', '!=' => '$ne', '<>' => '$ne', '<' => '$lt', '<=' => '$lte', '>' => '$gt', '>=' => '$gte', 'asc' => 1, 'desc' => -1)





* Visibility: **private**


### $query

    private array<mixed,string> $query = array('select' => array(), 'condition' => array(), 'limit' => -1, 'offset' => -1, 'order' => null, 'params' => array())





* Visibility: **private**


### $cursor

    private \MongoCursor $cursor = null





* Visibility: **private**


### $collection

    private \MongoCollection $collection = null





* Visibility: **private**


### $limit

    public integer $limit





* Visibility: **public**


### $offset

    public integer $offset





* Visibility: **public**


Methods
-------


### __construct

    mixed MongoDbCriteria::__construct(array $forMergeCondition)

MongoDbCriteria constructor.



* Visibility: **public**


#### Arguments
* $forMergeCondition **array**



### mergeWithArray

    \MongoDbCriteria MongoDbCriteria::mergeWithArray(array $query)





* Visibility: **public**


#### Arguments
* $query **array**



### checkTopLevelOperators

    mixed MongoDbCriteria::checkTopLevelOperators()





* Visibility: **private**




### getConditions

    array<mixed,\mixed> MongoDbCriteria::getConditions(boolean $nullOnEmpty)





* Visibility: **public**


#### Arguments
* $nullOnEmpty **boolean**



### setCollection

    mixed MongoDbCriteria::setCollection(\MongoCollection $collection)





* Visibility: **public**


#### Arguments
* $collection **MongoCollection**



### setCursor

    mixed MongoDbCriteria::setCursor(\MongoCursor $cursor)





* Visibility: **public**


#### Arguments
* $cursor **MongoCursor**



### select

    \MongoDbCriteria MongoDbCriteria::select(string|array<mixed,string> $fields)

Можно указать строкой через запятую, можно массив строк передать



* Visibility: **public**


#### Arguments
* $fields **string|array&lt;mixed,string&gt;**



### mergeOrderFields

    mixed MongoDbCriteria::mergeOrderFields(array $fields)

Как использовать:
1) Можно передать просто массив строк полей, и по всем полям будет сортировка ASC
2) Можно передать массив массивов:
 например
   [
     'id'=>'ASC',
     'name'=>'DESC',
   ]



* Visibility: **public**


#### Arguments
* $fields **array**



### hasOrderField

    boolean MongoDbCriteria::hasOrderField(string $field)





* Visibility: **private**


#### Arguments
* $field **string**



### orderBy

    \MongoDbCriteria MongoDbCriteria::orderBy(string $field, string $arrow, boolean $multisort)





* Visibility: **public**


#### Arguments
* $field **string**
* $arrow **string**
* $multisort **boolean**



### replaceOperator

    string MongoDbCriteria::replaceOperator(string $operator)





* Visibility: **private**


#### Arguments
* $operator **string**



### setLimit

    \MongoDbCriteria MongoDbCriteria::setLimit(integer $limit)





* Visibility: **public**


#### Arguments
* $limit **integer**



### setOffset

    \MongoDbCriteria MongoDbCriteria::setOffset(integer $offset)





* Visibility: **public**


#### Arguments
* $offset **integer**



### compare

    mixed MongoDbCriteria::compare(string $field, mixed $value, string $booleanOperator)





* Visibility: **public**


#### Arguments
* $field **string**
* $value **mixed**
* $booleanOperator **string**



### addCondition

    \MongoDbCriteria MongoDbCriteria::addCondition(string $field, string $compareOperator, mixed $value, string $booleanOperator)





* Visibility: **public**


#### Arguments
* $field **string**
* $compareOperator **string**
* $value **mixed**
* $booleanOperator **string**



### addExistsCondition

    \MongoDbCriteria MongoDbCriteria::addExistsCondition(string $field, string $booleanOperator)





* Visibility: **public**


#### Arguments
* $field **string**
* $booleanOperator **string**



### compareLike

    \MongoDbCriteria MongoDbCriteria::compareLike(string $field, mixed $value, string $booleanOperator)





* Visibility: **public**


#### Arguments
* $field **string**
* $value **mixed**
* $booleanOperator **string**



### addLikeCondition

    \MongoDbCriteria MongoDbCriteria::addLikeCondition(string $field, mixed $value, string $booleanOperator)





* Visibility: **public**


#### Arguments
* $field **string**
* $value **mixed**
* $booleanOperator **string**



### compareDate

    \MongoDbCriteria MongoDbCriteria::compareDate(string $field, integer|string|\MongoDate $value, string $booleanOperator)





* Visibility: **public**


#### Arguments
* $field **string**
* $value **integer|string|MongoDate**
* $booleanOperator **string**



### addRegexpCondition

    \MongoDbCriteria MongoDbCriteria::addRegexpCondition(string $field, \MongoRegex $regex, string $booleanOperator)





* Visibility: **public**


#### Arguments
* $field **string**
* $regex **MongoRegex**
* $booleanOperator **string**



### addSubDocumentCondition

    mixed MongoDbCriteria::addSubDocumentCondition($field, $subField, $operator, $value, $booleanOperator)





* Visibility: **public**


#### Arguments
* $field **mixed**
* $subField **mixed**
* $operator **mixed**
* $value **mixed**
* $booleanOperator **mixed**



### addRawCondition

    \MongoDbCriteria MongoDbCriteria::addRawCondition(string $field, array $rawExpression, string $booleanOperator)





* Visibility: **public**


#### Arguments
* $field **string**
* $rawExpression **array**
* $booleanOperator **string**



### setCondition

    \MongoDbCriteria MongoDbCriteria::setCondition(array $expression)

Add raw expression



* Visibility: **public**


#### Arguments
* $expression **array**



### addNearCondition

    mixed MongoDbCriteria::addNearCondition($field, \GeoPoint $point, $booleanOperator)





* Visibility: **public**


#### Arguments
* $field **mixed**
* $point **[GeoPoint](GeoPoint.md)**
* $booleanOperator **mixed**



### addInCondition

    \MongoDbCriteria MongoDbCriteria::addInCondition(string $field, array $values, string $booleanOperator)





* Visibility: **public**


#### Arguments
* $field **string**
* $values **array**
* $booleanOperator **string**



### addNotInCondition

    \MongoDbCriteria MongoDbCriteria::addNotInCondition(string $field, array $values, string $booleanOperator)





* Visibility: **public**


#### Arguments
* $field **string**
* $values **array**
* $booleanOperator **string**



### mergeWith

    \MongoDbCriteria MongoDbCriteria::mergeWith(array|\MongoDbCriteria $criteria)





* Visibility: **public**


#### Arguments
* $criteria **array|[array](MongoDbCriteria.md)**



### mergeWithBuilder

    \MongoDbCriteria MongoDbCriteria::mergeWithBuilder(\MongoDbCriteria $builder)





* Visibility: **public**


#### Arguments
* $builder **[MongoDbCriteria](MongoDbCriteria.md)**



### getQuery

    array<mixed,\string> MongoDbCriteria::getQuery()





* Visibility: **public**




### buildCursor

    \MongoCursor MongoDbCriteria::buildCursor()





* Visibility: **public**




### getSelect

    array<mixed,string> MongoDbCriteria::getSelect()





* Visibility: **public**




### configureCursor

    mixed MongoDbCriteria::configureCursor()





* Visibility: **public**




### getOffset

    integer MongoDbCriteria::getOffset()





* Visibility: **public**




### getLimit

    integer MongoDbCriteria::getLimit()





* Visibility: **public**




### getOrder

    array<mixed,string>|null MongoDbCriteria::getOrder()





* Visibility: **public**




### validate

    mixed MongoDbCriteria::validate(\MongoRecord $model)





* Visibility: **public**


#### Arguments
* $model **[MongoRecord](MongoRecord.md)**



### removeCondition

    mixed MongoDbCriteria::removeCondition($field)





* Visibility: **public**


#### Arguments
* $field **mixed**



### __debugInfo

    array<mixed,\string> MongoDbCriteria::__debugInfo()





* Visibility: **public**



