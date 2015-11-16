MongoDataProvider
===============

luuk. 2015




* Class name: MongoDataProvider
* Namespace: 
* Parent class: CActiveDataProvider





Properties
----------


### $model

    public \MongoRecord $model





* Visibility: **public**


### $keyAttribute

    public string $keyAttribute = 'id'





* Visibility: **public**


### $_criteria

    private \MongoDbCriteria $_criteria





* Visibility: **private**


### $_countCriteria

    private \MongoDbCriteria $_countCriteria





* Visibility: **private**


### $_pagination

    private \MongoPagination $_pagination





* Visibility: **private**


Methods
-------


### __construct

    mixed MongoDataProvider::__construct(mixed $modelClass, array $config)

Constructor.



* Visibility: **public**


#### Arguments
* $modelClass **mixed** - &lt;p&gt;the model class (e.g. &#039;Post&#039;) or the model finder instance
(e.g. &lt;code&gt;Post::model()&lt;/code&gt;, &lt;code&gt;Post::model()-&gt;published()&lt;/code&gt;).&lt;/p&gt;
* $config **array** - &lt;p&gt;configuration (name=&gt;value) to be applied as the initial property values of this class.&lt;/p&gt;



### getModel

    \MongoRecord MongoDataProvider::getModel(string $className)

Given active record class name returns new model instance.



* Visibility: **protected**


#### Arguments
* $className **string** - &lt;p&gt;active record class name.&lt;/p&gt;



### fetchData

    array MongoDataProvider::fetchData()

Fetches the data from the persistent data storage.



* Visibility: **protected**




### getCriteria

    \MongoDbCriteria MongoDataProvider::getCriteria()

Returns the query criteria.



* Visibility: **public**




### setCriteria

    mixed MongoDataProvider::setCriteria(\MongoDbCriteria|array $value)

Sets the query criteria.



* Visibility: **public**


#### Arguments
* $value **[MongoDbCriteria](MongoDbCriteria.md)|array** - &lt;p&gt;the query criteria. This can be either a CDbCriteria object or an array
representing the query criteria.&lt;/p&gt;



### getPagination

    \MongoPagination|false MongoDataProvider::getPagination(string $className)

Returns the pagination object.



* Visibility: **public**


#### Arguments
* $className **string** - &lt;p&gt;the pagination object class name. Parameter is available since version 1.1.13.&lt;/p&gt;



### getSort

    \MongoSort MongoDataProvider::getSort(string $className)

Returns the sorting object.



* Visibility: **public**


#### Arguments
* $className **string** - &lt;p&gt;the sorting object class name. Parameter is available since version 1.1.13.&lt;/p&gt;



### calculateTotalItemCount

    integer MongoDataProvider::calculateTotalItemCount()

Calculates the total number of data items.



* Visibility: **protected**




### getCountCriteria

    \MongoDbCriteria MongoDataProvider::getCountCriteria()

Returns the count query criteria.



* Visibility: **public**




### setCountCriteria

    mixed MongoDataProvider::setCountCriteria(\CDbCriteria|array $value)

Sets the count query criteria.



* Visibility: **public**


#### Arguments
* $value **CDbCriteria|array** - &lt;p&gt;the count query criteria. This can be either a CDbCriteria object
or an array representing the query criteria.&lt;/p&gt;


