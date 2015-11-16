GeoPoint
===============

luuk. 2015




* Class name: GeoPoint
* Namespace: 





Properties
----------


### $latitude

    private double $latitude





* Visibility: **private**


### $longitude

    private double $longitude





* Visibility: **private**


### $minDistance

    private integer $minDistance





* Visibility: **private**


### $maxDistance

    private integer $maxDistance





* Visibility: **private**


Methods
-------


### __construct

    mixed GeoPoint::__construct(double $latitude, double $longitude, integer $minDistance, integer $maxDistance)





* Visibility: **public**


#### Arguments
* $latitude **double** - &lt;p&gt;Широта&lt;/p&gt;
* $longitude **double** - &lt;p&gt;Долгота&lt;/p&gt;
* $minDistance **integer** - &lt;p&gt;Минимальная дистанция в километрах&lt;/p&gt;
* $maxDistance **integer** - &lt;p&gt;Максимальная дистанция в километрах&lt;/p&gt;



### getMinDistance

    integer GeoPoint::getMinDistance()





* Visibility: **public**




### setMinDistance

    mixed GeoPoint::setMinDistance(integer $minDistance)





* Visibility: **public**


#### Arguments
* $minDistance **integer**



### getMaxDistance

    integer GeoPoint::getMaxDistance()





* Visibility: **public**




### setMaxDistance

    mixed GeoPoint::setMaxDistance(integer $maxDistance)





* Visibility: **public**


#### Arguments
* $maxDistance **integer**



### getLatitude

    mixed GeoPoint::getLatitude()





* Visibility: **public**




### getLongitude

    mixed GeoPoint::getLongitude()





* Visibility: **public**




### hasAllDistances

    boolean GeoPoint::hasAllDistances()





* Visibility: **public**




### hasMaxDistance

    boolean GeoPoint::hasMaxDistance()





* Visibility: **public**




### hasMinDistance

    boolean GeoPoint::hasMinDistance()





* Visibility: **public**



