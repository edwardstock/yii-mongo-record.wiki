MongoRecord
===============

Description of MongoRecord




* Class name: MongoRecord
* Namespace: 
* This is an **abstract** class
* Parent class: CModel



Constants
----------


### BELONGS_TO

    const BELONGS_TO = 'BelongsTo'





### HAS_ONE

    const HAS_ONE = 'HasOne'





### HAS_MANY

    const HAS_MANY = 'HasMany'





### HAS_RELATION_WITH

    const HAS_RELATION_WITH = 'HasRelationWith'





### DATE_FORMAT

    const DATE_FORMAT = 'd/m/Y H:i:s'





Properties
----------


### $_models

    private $this $_models = array()





* Visibility: **private**
* This property is **static**.


### $id

    public \MongoId $id





* Visibility: **public**


### $safe

    public boolean $safe = true





* Visibility: **public**


### $limit

    public integer $limit





* Visibility: **public**


### $skip

    public integer $skip





* Visibility: **public**


### $useCursor

    public boolean $useCursor = true





* Visibility: **public**


### $fsync

    protected boolean $fsync = true

Forces the mongod process to flush all pending writes from the storage layer to disk



* Visibility: **protected**


### $db

    private \MongoDB $db





* Visibility: **private**


### $isNew

    private boolean $isNew





* Visibility: **private**


### $criteria

    private \MongoDbCriteria $criteria





* Visibility: **private**


### $_attributes

    private array $_attributes = array()





* Visibility: **private**


### $relations

    private array<mixed,\MongoRecord> $relations = array()

Loaded relations



* Visibility: **private**


### $aggregation

    public \MongoAggregation $aggregation





* Visibility: **public**


### $isNewRecord

    public boolean $isNewRecord





* Visibility: **public**


### $primaryKey

    public string $primaryKey





* Visibility: **public**


### $collection

    public \MongoCollection $collection





* Visibility: **public**


### $collectionName

    public string $collectionName





* Visibility: **public**


### $dbCriteria

    public \MongoDbCriteria $dbCriteria





* Visibility: **public**


Methods
-------


### __construct

    mixed MongoRecord::__construct(string $arg)





* Visibility: **public**


#### Arguments
* $arg **string**



### init

    mixed MongoRecord::init(array $arguments)

Use this instead of __construct()



* Visibility: **public**


#### Arguments
* $arguments **array** - &lt;p&gt;Constructor args&lt;/p&gt;



### setIsNewRecord

    mixed MongoRecord::setIsNewRecord(boolean $value)





* Visibility: **public**


#### Arguments
* $value **boolean** - &lt;p&gt;whether the record is new and should be inserted when calling {@link save}.&lt;/p&gt;



### afterConstruct

    mixed MongoRecord::afterConstruct()

This method is invoked after a record instance is created by new operator.

The default implementation raises the \onAfterConstruct event.
You may override this method to do postprocessing after record creation.
Make sure you call the parent implementation so that the event is raised properly.

* Visibility: **protected**




### onAfterConstruct

    mixed MongoRecord::onAfterConstruct(\CEvent $event)

This event is raised after the record instance is created by new operator.



* Visibility: **public**


#### Arguments
* $event **CEvent** - &lt;p&gt;the event parameter&lt;/p&gt;



### validateModels

    string MongoRecord::validateModels(static|array<mixed,static>|\MongoRecord|array<mixed,\MongoRecord> $models, array $attributes, boolean $loadInput)

Validates one or several models and returns the results in JSON format.

This is a helper method that simplifies the way of writing AJAX validation code.

* Visibility: **public**
* This method is **static**.


#### Arguments
* $models **static|array&lt;mixed,static&gt;|[static](MongoRecord.md)|array&lt;mixed,\MongoRecord&gt;**
* $attributes **array** - &lt;p&gt;list of attributes that should be validated. Defaults to null,
meaning any attribute listed in the applicable validation rules of the models should be
validated. If this parameter is given as a list of attributes, only
the listed attributes will be validated.&lt;/p&gt;
* $loadInput **boolean** - &lt;p&gt;whether to load the data from $_POST array in this method.
If this is true, the model will be populated from &lt;code&gt;$_POST[ModelClass]&lt;/code&gt;.&lt;/p&gt;



### __get

    mixed MongoRecord::__get(string $name)

PHP getter magic method.

This method is overridden so that AR attributes can be accessed like properties.

* Visibility: **public**


#### Arguments
* $name **string** - &lt;p&gt;property name&lt;/p&gt;



### __set

    mixed|void MongoRecord::__set(string $name, mixed $value)

PHP setter magic method.

This method is overridden so that AR attributes can be accessed like properties.

* Visibility: **public**


#### Arguments
* $name **string** - &lt;p&gt;property name&lt;/p&gt;
* $value **mixed** - &lt;p&gt;property value&lt;/p&gt;



### relations

    array MongoRecord::relations()





* Visibility: **public**




### getRelated

    \MongoRecord|array<mixed,\MongoRecord>|boolean MongoRecord::getRelated(string $name)

Связи по ObjectId соединяются только через строки!



* Visibility: **public**


#### Arguments
* $name **string**



### model

    \MongoRecord MongoRecord::model(string $className)





* Visibility: **public**
* This method is **static**.


#### Arguments
* $className **string**



### find

    $this|null MongoRecord::find(\MongoDbCriteria|array|null $query, boolean $mergeCriteria)





* Visibility: **public**


#### Arguments
* $query **[MongoDbCriteria](MongoDbCriteria.md)|array|null**
* $mergeCriteria **boolean**



### getDbCriteria

    \MongoDbCriteria MongoRecord::getDbCriteria()





* Visibility: **public**




### getCollection

    \MongoCollection MongoRecord::getCollection()





* Visibility: **public**




### getDbConnection

    \MongoDB MongoRecord::getDbConnection()





* Visibility: **public**




### getCollectionName

    mixed MongoRecord::getCollectionName()

Collection name



* Visibility: **public**
* This method is **abstract**.




### afterFind

    mixed MongoRecord::afterFind()

This method is invoked after each record is instantiated by a find method.

The default implementation raises the \onAfterFind event.
You may override this method to do postprocessing after each newly found record is instantiated.
Make sure you call the parent implementation so that the event is raised properly.

* Visibility: **protected**




### onAfterFind

    mixed MongoRecord::onAfterFind(\CEvent $event)

This event is raised after the record is instantiated by a find method.



* Visibility: **public**


#### Arguments
* $event **CEvent** - &lt;p&gt;the event parameter&lt;/p&gt;



### instantiate

    \CActiveRecord MongoRecord::instantiate(array $document)

Creates an active record instance.

This method is called by \populateRecord and \populateRecords.
You may override this method if the instance being created
depends the attributes that are to be populated to the record.
For example, by creating a record based on the value of a column,
you may implement the so-called single-table inheritance mapping.

* Visibility: **protected**


#### Arguments
* $document **array** - &lt;p&gt;list of attribute values for the active records.&lt;/p&gt;



### findAll

    array<mixed,$this> MongoRecord::findAll(\MongoDbCriteria|array|null $query)





* Visibility: **public**


#### Arguments
* $query **[MongoDbCriteria](MongoDbCriteria.md)|array|null**



### populateRecords

    array MongoRecord::populateRecords(\MongoCursor $documents)





* Visibility: **protected**


#### Arguments
* $documents **MongoCursor**



### setAttribute

    boolean MongoRecord::setAttribute(string $name, mixed $value)

Sets the named attribute value.

You may also use $this->AttributeName to set the attribute value.

* Visibility: **public**


#### Arguments
* $name **string** - &lt;p&gt;the attribute name&lt;/p&gt;
* $value **mixed** - &lt;p&gt;the attribute value.&lt;/p&gt;



### getStringDate

    string MongoRecord::getStringDate(string $field, string $format)





* Visibility: **public**


#### Arguments
* $field **string**
* $format **string**



### getFormattedDate

    \DateTime|mixed MongoRecord::getFormattedDate(string|\MongoDate $field)





* Visibility: **public**


#### Arguments
* $field **string|MongoDate**



### distinct

    array<mixed,mixed> MongoRecord::distinct($field, \MongoDbCriteria|array $query)





* Visibility: **public**


#### Arguments
* $field **mixed**
* $query **[MongoDbCriteria](MongoDbCriteria.md)|array**



### setDbCriteria

    mixed MongoRecord::setDbCriteria(\MongoDbCriteria|null $criteria)





* Visibility: **public**


#### Arguments
* $criteria **[MongoDbCriteria](MongoDbCriteria.md)|null**



### save

    boolean MongoRecord::save(boolean|true $runValidation, null $attributes)





* Visibility: **public**


#### Arguments
* $runValidation **boolean|true**
* $attributes **null**



### getIsNewRecord

    boolean MongoRecord::getIsNewRecord()





* Visibility: **public**




### insert

    boolean MongoRecord::insert(null $attributes)

Save document to database



* Visibility: **public**


#### Arguments
* $attributes **null**



### beforeSave

    boolean MongoRecord::beforeSave()

This method is invoked before saving a record (after validation, if any).

The default implementation raises the \onBeforeSave event.
You may override this method to do any preparation work for record saving.
Use \isNewRecord to determine whether the saving is
for inserting or updating record.
Make sure you call the parent implementation so that the event is raised properly.

* Visibility: **protected**




### onBeforeSave

    mixed MongoRecord::onBeforeSave(\CEvent $event)

This event is raised before the record is saved.



* Visibility: **public**


#### Arguments
* $event **CEvent** - &lt;p&gt;the event parameter&lt;/p&gt;



### getAttributes

    array MongoRecord::getAttributes(array $names, boolean $includeId)

Returns all attribute values.



* Visibility: **public**


#### Arguments
* $names **array** - &lt;p&gt;list of attributes whose value needs to be returned.
Defaults to null, meaning all attributes as listed in {@link attributeNames} will be returned.
If it is an array, only the attributes in the array will be returned.&lt;/p&gt;
* $includeId **boolean**



### afterSave

    mixed MongoRecord::afterSave()

This method is invoked after saving a record successfully.

The default implementation raises the \onAfterSave event.
You may override this method to do postprocessing after record saving.
Make sure you call the parent implementation so that the event is raised properly.

* Visibility: **protected**




### onAfterSave

    mixed MongoRecord::onAfterSave(\CEvent $event)

This event is raised after the record is saved.



* Visibility: **public**


#### Arguments
* $event **CEvent** - &lt;p&gt;the event parameter&lt;/p&gt;



### update

    boolean MongoRecord::update(null $attributes)

Update record in database with data from document



* Visibility: **public**


#### Arguments
* $attributes **null**



### getPrimaryKey

    string MongoRecord::getPrimaryKey()





* Visibility: **public**




### updateById

    boolean MongoRecord::updateById($id, array $values)





* Visibility: **public**


#### Arguments
* $id **mixed**
* $values **array**



### __isset

    boolean MongoRecord::__isset(string $name)

Checks if a property value is null.

This method overrides the parent implementation by checking
if the named attribute is null or not.

* Visibility: **public**


#### Arguments
* $name **string** - &lt;p&gt;the property name or the event name&lt;/p&gt;



### getAttribute

    mixed MongoRecord::getAttribute(string $name, mixed $default)





* Visibility: **public**


#### Arguments
* $name **string**
* $default **mixed**



### updateAll

    boolean MongoRecord::updateAll(array|\MongoDbCriteria $criteria, array $document)

Update record in database with data from document



* Visibility: **public**


#### Arguments
* $criteria **array|[array](MongoDbCriteria.md)**
* $document **array**



### saveAttributes

    boolean MongoRecord::saveAttributes(array $attributes, boolean $multiple)

Merge attributes with document



* Visibility: **public**


#### Arguments
* $attributes **array**
* $multiple **boolean** - &lt;p&gt;Use TRUE only if u using criteria for update multiple rows without _id in criteria&lt;/p&gt;



### delete

    boolean MongoRecord::delete()

Remove record from database



* Visibility: **public**




### beforeDelete

    boolean MongoRecord::beforeDelete()

This method is invoked before deleting a record.

The default implementation raises the \onBeforeDelete event.
You may override this method to do any preparation work for record deletion.
Make sure you call the parent implementation so that the event is raised properly.

* Visibility: **protected**




### onBeforeDelete

    mixed MongoRecord::onBeforeDelete(\CEvent $event)

This event is raised before the record is deleted.



* Visibility: **public**


#### Arguments
* $event **CEvent** - &lt;p&gt;the event parameter&lt;/p&gt;



### deleteById

    boolean MongoRecord::deleteById(string $id)

Remove record with specific $id from database



* Visibility: **public**


#### Arguments
* $id **string** - &lt;p&gt;record id to remove&lt;/p&gt;



### afterDelete

    mixed MongoRecord::afterDelete()

This method is invoked after deleting a record.

The default implementation raises the \onAfterDelete event.
You may override this method to do postprocessing after the record is deleted.
Make sure you call the parent implementation so that the event is raised properly.

* Visibility: **protected**




### onAfterDelete

    mixed MongoRecord::onAfterDelete(\CEvent $event)

This event is raised after the record is deleted.



* Visibility: **public**


#### Arguments
* $event **CEvent** - &lt;p&gt;the event parameter&lt;/p&gt;



### deleteAll

    integer MongoRecord::deleteAll(array $criteria)

Remove all record that match with criteria from database



* Visibility: **public**


#### Arguments
* $criteria **array** - &lt;p&gt;record criteria to remove&lt;/p&gt;



### refresh

    boolean MongoRecord::refresh()

Refresh record by repull data from database



* Visibility: **public**




### findById

    \MongoRecord MongoRecord::findById(\MongoId|string $id)





* Visibility: **public**


#### Arguments
* $id **MongoId|string**



### count

    integer MongoRecord::count(\MongoDbCriteria|array|null $query)





* Visibility: **public**


#### Arguments
* $query **[MongoDbCriteria](MongoDbCriteria.md)|array|null**



### sort

    \MongoRecord MongoRecord::sort(array $fields)





* Visibility: **public**


#### Arguments
* $fields **array**



### select

    \MongoRecord MongoRecord::select(array<mixed,string>|string $fields)





* Visibility: **public**


#### Arguments
* $fields **array&lt;mixed,string&gt;|string** - &lt;p&gt;Array or field list with comma&lt;/p&gt;



### limit

    \MongoRecord MongoRecord::limit(integer $limit)

Limit criteria



* Visibility: **public**


#### Arguments
* $limit **integer**



### exists

    boolean MongoRecord::exists(string $field, mixed $value)

Ищет наличие документа по  полю => значению



* Visibility: **public**


#### Arguments
* $field **string**
* $value **mixed**



### aggregate

    array MongoRecord::aggregate(array $pipeline, array $op, array $pipelineOperators)

Aggregation framework



* Visibility: **public**


#### Arguments
* $pipeline **array**
* $op **array**
* $pipelineOperators **array**



### getAggregation

    \MongoAggregation MongoRecord::getAggregation()

Билдер для аггрегации



* Visibility: **public**




### toArray

    array MongoRecord::toArray()

Return collection object as array



* Visibility: **public**




### cache

    \MongoRecord MongoRecord::cache($time, $dependency)

This is dummy method.



* Visibility: **public**


#### Arguments
* $time **mixed**
* $dependency **mixed**



### beforeFind

    mixed MongoRecord::beforeFind()

This method is invoked before an AR finder executes a find call.

The find calls include \find, \findAll, \findByPk,
\findAllByPk, \findByAttributes and \findAllByAttributes.
The default implementation raises the \onBeforeFind event.
If you override this method, make sure you call the parent implementation
so that the event is raised properly.

* Visibility: **protected**




### onBeforeFind

    mixed MongoRecord::onBeforeFind(\CEvent $event)

This event is raised before an AR finder performs a find call.



* Visibility: **public**


#### Arguments
* $event **CEvent** - &lt;p&gt;the event parameter&lt;/p&gt;


