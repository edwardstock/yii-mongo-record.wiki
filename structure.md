<?xml version="1.0" encoding="utf-8"?>
<project title="API Documentation" version="2.8.5">
  <partials/>
  <file path="Connection/MongoDbConnection.php" generated-path="Connection.MongoDbConnection.html" hash="8881dde8f6b84f8a1d686921763d2e33" package="Default">
    <docblock line="0">
      <description></description>
      <long-description></long-description>
      <tag name="package" line="0" description="Default"/>
    </docblock>
    <class final="false" abstract="false" namespace="" line="19" package="Default">
      <extends>\CApplicationComponent</extends>
      <name>MongoDbConnection</name>
      <full_name>\MongoDbConnection</full_name>
      <docblock line="19">
        <description>This is a MongoDbConnection component that used for connect to mongoDb database</description>
        <long-description>Usage: in config file in "components" array, insert following:

'mongodb'=&gt;[
       'class'=&gt;'path.to.mongo.Mongo.Connection.MongoDbConnection',
       'host'=&gt;'localhost',
       'user'=&gt;'mongo_user',
       'password'=&gt;'mongo_password',
       'db'=&gt;'my_db_name',
   ],</long-description>
        <tag name="author" line="19" description="yohan"/>
        <tag name="author" line="19" description="Eduard Maximovich"/>
        <tag name="package" line="19" description="Default"/>
      </docblock>
      <property static="false" visibility="private" namespace="" line="25" package="Default">
        <name>$dbConnection</name>
        <full_name>\MongoDbConnection::dbConnection</full_name>
        <default></default>
        <docblock line="25">
          <description></description>
          <long-description></long-description>
          <tag name="var" line="25" description="" type="\MongoClient" variable="">
            <type>\MongoClient</type>
          </tag>
        </docblock>
      </property>
      <property static="false" visibility="private" namespace="" line="30" package="Default">
        <name>$db</name>
        <full_name>\MongoDbConnection::db</full_name>
        <default></default>
        <docblock line="30">
          <description></description>
          <long-description></long-description>
          <tag name="var" line="30" description="" type="string" variable="">
            <type>string</type>
          </tag>
        </docblock>
      </property>
      <property static="false" visibility="private" namespace="" line="35" package="Default">
        <name>$user</name>
        <full_name>\MongoDbConnection::user</full_name>
        <default></default>
        <docblock line="35">
          <description></description>
          <long-description></long-description>
          <tag name="var" line="35" description="" type="string" variable="">
            <type>string</type>
          </tag>
        </docblock>
      </property>
      <property static="false" visibility="private" namespace="" line="40" package="Default">
        <name>$password</name>
        <full_name>\MongoDbConnection::password</full_name>
        <default></default>
        <docblock line="40">
          <description></description>
          <long-description></long-description>
          <tag name="var" line="40" description="" type="string" variable="">
            <type>string</type>
          </tag>
        </docblock>
      </property>
      <property static="false" visibility="private" namespace="" line="45" package="Default">
        <name>$port</name>
        <full_name>\MongoDbConnection::port</full_name>
        <default>27017</default>
        <docblock line="45">
          <description></description>
          <long-description></long-description>
          <tag name="var" line="45" description="" type="integer" variable="">
            <type>integer</type>
          </tag>
        </docblock>
      </property>
      <property static="false" visibility="private" namespace="" line="50" package="Default">
        <name>$host</name>
        <full_name>\MongoDbConnection::host</full_name>
        <default>'localhost'</default>
        <docblock line="50">
          <description></description>
          <long-description></long-description>
          <tag name="var" line="50" description="" type="string" variable="">
            <type>string</type>
          </tag>
        </docblock>
      </property>
      <property static="false" visibility="private" namespace="" line="56" package="Default">
        <name>$driverOptions</name>
        <full_name>\MongoDbConnection::driverOptions</full_name>
        <default>array()</default>
        <docblock line="56">
          <description>Driver options</description>
          <long-description></long-description>
          <tag name="var" line="56" description="" type="array" variable="">
            <type>array</type>
          </tag>
        </docblock>
      </property>
      <property static="false" visibility="private" namespace="" line="62" package="Default">
        <name>$options</name>
        <full_name>\MongoDbConnection::options</full_name>
        <default>array('connect' =&gt; true)</default>
        <docblock line="62">
          <description>Basic options</description>
          <long-description></long-description>
          <tag name="var" line="62" description="" type="array" variable="">
            <type>array</type>
          </tag>
        </docblock>
      </property>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="67" package="Default">
        <name>getDb</name>
        <full_name>\MongoDbConnection::getDb()</full_name>
        <docblock line="67">
          <description></description>
          <long-description></long-description>
          <tag name="return" line="67" description="" type="\MongoDB">
            <type>\MongoDB</type>
          </tag>
        </docblock>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="75" package="Default">
        <name>setDb</name>
        <full_name>\MongoDbConnection::setDb()</full_name>
        <docblock line="75">
          <description></description>
          <long-description></long-description>
          <tag name="param" line="75" description="" type="string" variable="$dbName">
            <type>string</type>
          </tag>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$dbName</name>
          <default></default>
          <type>string</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="84" package="Default">
        <name>getConnection</name>
        <full_name>\MongoDbConnection::getConnection()</full_name>
        <docblock line="84">
          <description></description>
          <long-description></long-description>
          <tag name="return" line="84" description="" type="\MongoClient">
            <type>\MongoClient</type>
          </tag>
          <tag name="throws" line="84" description="" type="\CDbException">
            <type>\CDbException</type>
          </tag>
        </docblock>
      </method>
      <method final="false" abstract="false" static="false" visibility="private" namespace="" line="103" package="Default">
        <name>buildConnectionString</name>
        <full_name>\MongoDbConnection::buildConnectionString()</full_name>
        <docblock line="103">
          <description></description>
          <long-description></long-description>
          <tag name="return" line="103" description="" type="string">
            <type>string</type>
          </tag>
        </docblock>
      </method>
      <method final="false" abstract="false" static="false" visibility="private" namespace="" line="111" package="Default">
        <name>buildAnonymousConnectionString</name>
        <full_name>\MongoDbConnection::buildAnonymousConnectionString()</full_name>
        <docblock line="111">
          <description></description>
          <long-description></long-description>
          <tag name="return" line="111" description="" type="string">
            <type>string</type>
          </tag>
        </docblock>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="116" package="Default">
        <name>init</name>
        <full_name>\MongoDbConnection::init()</full_name>
        <docblock line="116">
          <description></description>
          <long-description></long-description>
        </docblock>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="127" package="Default">
        <name>getUser</name>
        <full_name>\MongoDbConnection::getUser()</full_name>
        <docblock line="127">
          <description></description>
          <long-description></long-description>
          <tag name="return" line="127" description="" type="string">
            <type>string</type>
          </tag>
        </docblock>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="135" package="Default">
        <name>setUser</name>
        <full_name>\MongoDbConnection::setUser()</full_name>
        <docblock line="135">
          <description></description>
          <long-description></long-description>
          <tag name="param" line="135" description="&lt;p&gt;Username&lt;/p&gt;" type="string" variable="$config">
            <type>string</type>
          </tag>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$config</name>
          <default></default>
          <type>string</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="143" package="Default">
        <name>getPassword</name>
        <full_name>\MongoDbConnection::getPassword()</full_name>
        <docblock line="143">
          <description></description>
          <long-description></long-description>
          <tag name="return" line="143" description="" type="string">
            <type>string</type>
          </tag>
        </docblock>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="151" package="Default">
        <name>setPassword</name>
        <full_name>\MongoDbConnection::setPassword()</full_name>
        <docblock line="151">
          <description></description>
          <long-description></long-description>
          <tag name="param" line="151" description="" type="string" variable="$config">
            <type>string</type>
          </tag>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$config</name>
          <default></default>
          <type>string</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="159" package="Default">
        <name>getHost</name>
        <full_name>\MongoDbConnection::getHost()</full_name>
        <docblock line="159">
          <description></description>
          <long-description></long-description>
          <tag name="return" line="159" description="" type="string">
            <type>string</type>
          </tag>
        </docblock>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="167" package="Default">
        <name>setHost</name>
        <full_name>\MongoDbConnection::setHost()</full_name>
        <docblock line="167">
          <description></description>
          <long-description></long-description>
          <tag name="param" line="167" description="" type="string" variable="$config">
            <type>string</type>
          </tag>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$config</name>
          <default></default>
          <type>string</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="175" package="Default">
        <name>getPort</name>
        <full_name>\MongoDbConnection::getPort()</full_name>
        <docblock line="175">
          <description></description>
          <long-description></long-description>
          <tag name="return" line="175" description="" type="integer">
            <type>integer</type>
          </tag>
        </docblock>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="183" package="Default">
        <name>setPort</name>
        <full_name>\MongoDbConnection::setPort()</full_name>
        <docblock line="183">
          <description></description>
          <long-description></long-description>
          <tag name="param" line="183" description="" type="integer" variable="$port">
            <type>integer</type>
          </tag>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$port</name>
          <default></default>
          <type>integer</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="192" package="Default">
        <name>setOptions</name>
        <full_name>\MongoDbConnection::setOptions()</full_name>
        <docblock line="192">
          <description></description>
          <long-description></long-description>
          <tag name="link" line="192" description="http://php.net/manual/ru/mongoclient.construct.php" link="http://php.net/manual/ru/mongoclient.construct.php"/>
          <tag name="param" line="192" description="" type="array" variable="$options">
            <type>array</type>
          </tag>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$options</name>
          <default></default>
          <type>array</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="201" package="Default">
        <name>setDriverOptions</name>
        <full_name>\MongoDbConnection::setDriverOptions()</full_name>
        <docblock line="201">
          <description></description>
          <long-description></long-description>
          <tag name="link" line="201" description="http://php.net/manual/ru/mongoclient.construct.php" link="http://php.net/manual/ru/mongoclient.construct.php"/>
          <tag name="param" line="201" description="" type="array" variable="$driverOptions">
            <type>array</type>
          </tag>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$driverOptions</name>
          <default></default>
          <type>array</type>
        </argument>
      </method>
    </class>
    <parse_markers>
      <error line="0" code="PPC:ERR-50000">No summary was found for this file</error>
      <error line="67" code="PPC:ERR-50008">No summary for method getDb()</error>
      <error line="75" code="PPC:ERR-50008">No summary for method setDb()</error>
      <error line="84" code="PPC:ERR-50008">No summary for method getConnection()</error>
      <error line="103" code="PPC:ERR-50008">No summary for method buildConnectionString()</error>
      <error line="111" code="PPC:ERR-50008">No summary for method buildAnonymousConnectionString()</error>
      <error line="116" code="PPC:ERR-50008">No summary for method init()</error>
      <error line="127" code="PPC:ERR-50008">No summary for method getUser()</error>
      <error line="135" code="PPC:ERR-50008">No summary for method setUser()</error>
      <error line="143" code="PPC:ERR-50008">No summary for method getPassword()</error>
      <error line="151" code="PPC:ERR-50008">No summary for method setPassword()</error>
      <error line="159" code="PPC:ERR-50008">No summary for method getHost()</error>
      <error line="167" code="PPC:ERR-50008">No summary for method setHost()</error>
      <error line="175" code="PPC:ERR-50008">No summary for method getPort()</error>
      <error line="183" code="PPC:ERR-50008">No summary for method setPort()</error>
      <error line="192" code="PPC:ERR-50008">No summary for method setOptions()</error>
      <error line="201" code="PPC:ERR-50008">No summary for method setDriverOptions()</error>
      <error line="25" code="PPC:ERR-50007">No summary for property $dbConnection</error>
      <error line="30" code="PPC:ERR-50007">No summary for property $db</error>
      <error line="35" code="PPC:ERR-50007">No summary for property $user</error>
      <error line="40" code="PPC:ERR-50007">No summary for property $password</error>
      <error line="45" code="PPC:ERR-50007">No summary for property $port</error>
      <error line="50" code="PPC:ERR-50007">No summary for property $host</error>
    </parse_markers>
    <source>eJy1Vktv2zgQPlu/YmoEtRykcruXAs46m8Yu0Eu2wXZ7agqDkmhLiEQKJJXECPzfd0hREmXLrtFgjRwizvDjPL55/PlXkRSeNzk/9+Ac/k1SCfhH4JazNV+Ec84YjVTKGUQ8LzijTIFKiIJS0hhWXOC5UQHFIa8uQUwUCYmkCKlRv0uyplNINQZbpWtYpRnVn8MGUw6BCEE2F3gsqVCInGX8KWXrqQUZGfA4HM2ufuhv+xtFGZESD0cFUUmgeGD0AmN/0Jof7Dk0unBhEi6VRsl4RDLz0RGjt0KLDfjSfHXkBRrxxEXc6jQnHT1j/yjfLONwyUhOG+nPC+vnNSlVgmHd8IQw9+BzXBIRwy15TnP+mEYJCieecb8nW/RZURZLmH8qiiyNiD6c19H2XjxvoFM+0PiPRFQA8yzVwoHGHRQifSSKwlnswF7u3pNKYI72r5yoqAN5omodzz31dN/kgiODZvDHx/cfPp4Ir1OOV5z8uxcXqEYF8EIHQbZYhrN73hvlr5UuYv746ULdEJlGJyLxFmNky2wEsytQoqQd0GtBVSmY5cFNjVOGmHpYlazixJqqReiPvcGLNxjYG2cKS/7dFYraLPvjd1eSZvixuPGtQhyOL73B1n2zIILkNpw6538jnw+8LM3LVsca0ACje1ay+4K18X6HnXCtEsGfJNzPF+Hn54iaMB122vWsejtdQeuYUzWz2QxYmWVj0FoDJTbVP+4FzVl4YxXh7ds6hDVBG5kFcTx1XwJGn9yyq+HDMs3iVvGbCa8/vqifsZxovjts0znC3xZoJunvP/+JcbbJeSlfa4dnjMHuEyXgV681iE3i4IzWoTJ5Naa5mfWHc8JGyp00BgsWN+APIUAAw+BbKvWk8cd4NBwPKyO0Dds9vnebWi/revtEQ6sDaerU1tCOrOlk8uKQZzt92aHM9ro+0Z3HkWMf2zZ343A7/H1bj+T0V0afaNRu5aUsVTU49gok2XRanV3aEnxjppRE5WXGSUxjv5ny47oEG0bc/1MylebUocXdlztoIOrmB4wrqOACuMso7iEQJTR6wJFaCruClMJMxAC+UdxMEqUK9Bc3oYBRNckJK0k2oWwScv5gFwoUVozanpKC/Sb0HTPf33urIXist9q1SUOwo03WPGLVu23WdK1ZDXUSjfZ9uLN87fejndC/9uWwC80bvW40Tfa1rnxBTve7odn+OhcMdq/5dss4brqz0PSkAKvvQPhR0m83AlY70ZGoa1ijsxPvapM66wPPUvZwoHREOTFVE5nZEqC7GLsyUrqKXMvM1tPsOYfNs2PF7+p3TW2XJaO1zKnAWbA3rXg7of4nbzqT8MhC5Kr5fXd3FqWdtbKra9zZ/gfttkQb</source>
  </file>
  <file path="DataProviding/MongoDataProvider.php" generated-path="DataProviding.MongoDataProvider.html" hash="d025972feb214abfb57e9e7952221673" package="Default">
    <docblock line="0">
      <description></description>
      <long-description></long-description>
      <tag name="package" line="0" description="Default"/>
    </docblock>
    <class final="false" abstract="false" namespace="" line="7" package="Default">
      <extends>\CActiveDataProvider</extends>
      <name>MongoDataProvider</name>
      <full_name>\MongoDataProvider</full_name>
      <docblock line="7">
        <description>luuk. 2015</description>
        <long-description></long-description>
        <tag name="author" line="7" description="Eduard Maximovich" link="mailto:edward.vstock@gmail.com"/>
        <tag name="package" line="7" description="Default"/>
      </docblock>
      <property static="false" visibility="public" namespace="" line="15" package="Default">
        <name>$model</name>
        <full_name>\MongoDataProvider::model</full_name>
        <default></default>
        <docblock line="15">
          <description></description>
          <long-description></long-description>
          <tag name="var" line="15" description="&lt;p&gt;the MR finder instance (eg &lt;code&gt;Post::model()&lt;/code&gt;).&#10;This property can be set by passing the finder instance as the first parameter&#10;to the constructor. For example, &lt;code&gt;Post::model()-&gt;published()&lt;/code&gt;.&lt;/p&gt;" type="\MongoRecord" variable="">
            <type>\MongoRecord</type>
          </tag>
          <tag name="since" line="15" description="1.1.3"/>
        </docblock>
      </property>
      <property static="false" visibility="public" namespace="" line="20" package="Default">
        <name>$keyAttribute</name>
        <full_name>\MongoDataProvider::keyAttribute</full_name>
        <default>'id'</default>
        <docblock line="20">
          <description></description>
          <long-description></long-description>
          <tag name="var" line="20" description="&lt;p&gt;the name of key attribute for {@link modelClass}. If not set,&#10;it means the primary key of the corresponding database table will be used.&lt;/p&gt;" type="string" variable="">
            <type>string</type>
          </tag>
        </docblock>
      </property>
      <property static="false" visibility="private" namespace="" line="25" package="Default">
        <name>$_criteria</name>
        <full_name>\MongoDataProvider::_criteria</full_name>
        <default></default>
        <docblock line="25">
          <description></description>
          <long-description></long-description>
          <tag name="var" line="25" description="" type="\MongoDbCriteria" variable="">
            <type>\MongoDbCriteria</type>
          </tag>
        </docblock>
      </property>
      <property static="false" visibility="private" namespace="" line="29" package="Default">
        <name>$_countCriteria</name>
        <full_name>\MongoDataProvider::_countCriteria</full_name>
        <default></default>
        <docblock line="29">
          <description></description>
          <long-description></long-description>
          <tag name="var" line="29" description="" type="\MongoDbCriteria" variable="">
            <type>\MongoDbCriteria</type>
          </tag>
        </docblock>
      </property>
      <property static="false" visibility="private" namespace="" line="34" package="Default">
        <name>$_pagination</name>
        <full_name>\MongoDataProvider::_pagination</full_name>
        <default></default>
        <docblock line="34">
          <description></description>
          <long-description></long-description>
          <tag name="var" line="34" description="" type="\MongoPagination" variable="">
            <type>\MongoPagination</type>
          </tag>
        </docblock>
      </property>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="42" package="Default">
        <name>__construct</name>
        <full_name>\MongoDataProvider::__construct()</full_name>
        <docblock line="42">
          <description>Constructor.</description>
          <long-description></long-description>
          <tag name="param" line="42" description="&lt;p&gt;the model class (e.g. 'Post') or the model finder instance&#10;(e.g. &lt;code&gt;Post::model()&lt;/code&gt;, &lt;code&gt;Post::model()-&gt;published()&lt;/code&gt;).&lt;/p&gt;" type="mixed" variable="$modelClass">
            <type>mixed</type>
          </tag>
          <tag name="param" line="42" description="&lt;p&gt;configuration (name=&gt;value) to be applied as the initial property values of this class.&lt;/p&gt;" type="array" variable="$config">
            <type>array</type>
          </tag>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$modelClass</name>
          <default></default>
          <type>mixed</type>
        </argument>
        <argument line="0" by_reference="false">
          <name>$config</name>
          <default>array()</default>
          <type>array</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="protected" namespace="" line="64" package="Default">
        <name>getModel</name>
        <full_name>\MongoDataProvider::getModel()</full_name>
        <docblock line="64">
          <description>Given active record class name returns new model instance.</description>
          <long-description></long-description>
          <tag name="param" line="64" description="&lt;p&gt;active record class name.&lt;/p&gt;" type="string" variable="$className">
            <type>string</type>
          </tag>
          <tag name="return" line="64" description="active record model instance." type="\MongoRecord">
            <type>\MongoRecord</type>
          </tag>
          <tag name="since" line="64" description="1.1.14"/>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$className</name>
          <default></default>
          <type>string</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="protected" namespace="" line="73" package="Default">
        <name>fetchData</name>
        <full_name>\MongoDataProvider::fetchData()</full_name>
        <docblock line="73">
          <description>Fetches the data from the persistent data storage.</description>
          <long-description></long-description>
          <tag name="return" line="73" description="list of data items" type="array">
            <type>array</type>
          </tag>
        </docblock>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="110" package="Default">
        <name>getCriteria</name>
        <full_name>\MongoDataProvider::getCriteria()</full_name>
        <docblock line="110">
          <description>Returns the query criteria.</description>
          <long-description></long-description>
          <tag name="return" line="110" description="the query criteria" type="\MongoDbCriteria">
            <type>\MongoDbCriteria</type>
          </tag>
        </docblock>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="123" package="Default">
        <name>setCriteria</name>
        <full_name>\MongoDataProvider::setCriteria()</full_name>
        <docblock line="123">
          <description>Sets the query criteria.</description>
          <long-description></long-description>
          <tag name="param" line="123" description="&lt;p&gt;the query criteria. This can be either a CDbCriteria object or an array&#10;representing the query criteria.&lt;/p&gt;" type="\MongoDbCriteria|array" variable="$value">
            <type>\MongoDbCriteria</type>
            <type>array</type>
          </tag>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$value</name>
          <default></default>
          <type>\MongoDbCriteria|array</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="133" package="Default">
        <name>getPagination</name>
        <full_name>\MongoDataProvider::getPagination()</full_name>
        <docblock line="133">
          <description>Returns the pagination object.</description>
          <long-description></long-description>
          <tag name="param" line="133" description="&lt;p&gt;the pagination object class name. Parameter is available since version 1.1.13.&lt;/p&gt;" type="string" variable="$className">
            <type>string</type>
          </tag>
          <tag name="return" line="133" description="the pagination object. If this is false, it means the pagination is disabled." type="\MongoPagination|false">
            <type>\MongoPagination</type>
            <type>false</type>
          </tag>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$className</name>
          <default>'MongoPagination'</default>
          <type>string</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="149" package="Default">
        <name>getSort</name>
        <full_name>\MongoDataProvider::getSort()</full_name>
        <docblock line="149">
          <description>Returns the sorting object.</description>
          <long-description></long-description>
          <tag name="param" line="149" description="&lt;p&gt;the sorting object class name. Parameter is available since version 1.1.13.&lt;/p&gt;" type="string" variable="$className">
            <type>string</type>
          </tag>
          <tag name="return" line="149" description="the sorting object. If this is false, it means the sorting is disabled." type="\MongoSort">
            <type>\MongoSort</type>
          </tag>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$className</name>
          <default>'MongoSort'</default>
          <type>string</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="protected" namespace="" line="160" package="Default">
        <name>calculateTotalItemCount</name>
        <full_name>\MongoDataProvider::calculateTotalItemCount()</full_name>
        <docblock line="160">
          <description>Calculates the total number of data items.</description>
          <long-description></long-description>
          <tag name="return" line="160" description="the total number of data items." type="integer">
            <type>integer</type>
          </tag>
        </docblock>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="176" package="Default">
        <name>getCountCriteria</name>
        <full_name>\MongoDataProvider::getCountCriteria()</full_name>
        <docblock line="176">
          <description>Returns the count query criteria.</description>
          <long-description></long-description>
          <tag name="return" line="176" description="the count query criteria." type="\MongoDbCriteria">
            <type>\MongoDbCriteria</type>
          </tag>
          <tag name="since" line="176" description="1.1.14"/>
        </docblock>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="190" package="Default">
        <name>setCountCriteria</name>
        <full_name>\MongoDataProvider::setCountCriteria()</full_name>
        <docblock line="190">
          <description>Sets the count query criteria.</description>
          <long-description></long-description>
          <tag name="param" line="190" description="&lt;p&gt;the count query criteria. This can be either a CDbCriteria object&#10;or an array representing the query criteria.&lt;/p&gt;" type="\CDbCriteria|array" variable="$value">
            <type>\CDbCriteria</type>
            <type>array</type>
          </tag>
          <tag name="since" line="190" description="1.1.14"/>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$value</name>
          <default></default>
          <type>\CDbCriteria|array</type>
        </argument>
      </method>
    </class>
    <parse_markers>
      <error line="0" code="PPC:ERR-50000">No summary was found for this file</error>
      <error line="25" code="PPC:ERR-50007">No summary for property $_criteria</error>
      <error line="29" code="PPC:ERR-50007">No summary for property $_countCriteria</error>
      <error line="34" code="PPC:ERR-50007">No summary for property $_pagination</error>
    </parse_markers>
    <source>eJytWNtuGzcQfZa+YgoI0G5gy3XTvliW42DTtAHq1kiC9qEoBGqXkljvRSW5cozE/97hZbUkTckKECCA7SXnPnPOMJevNuvNcHj24sUQXkDZtncT+OH785/UX9ekleuGw89FS3gBN+QTq5oty9dwSYt7/DTZCtnkd9erirBykjfVFYqdDfOSCAE3Tb1q3hBJbjkKFZQD/SRpXQjIXueSbal7Nvw8HCgfBsrslnAj/Z7mDRqWawo372HJaqWF1UKSOqeQ0BVc5k1Br24bIS8uKvy1TNLLM/0tnWhlH9dMwIY3G8rlA+SkhgUFQSUsHmCDbrJ6pfWHyomwn7mQeJGTikp0U6mUjT7KG7zL21w2fAJvGxUeqTYlPYk5dXq1aRclE2ta7Dw0Dl6jC2jvfHI+eak+nA0H+moOIy07DRKDNjufa3QKmiXc0QcgEr8vWokuoyufr0tW34FWkKlqPE7g3RLqRqrYT7Q2JqGipDZxbjirCH/QqlCjiY9zKjZNXSh7BRZrQQQF/FFSuGdlqTLZClpMArdRx+udNzMYs2I8HcbK+2aRcYZZZaTTwNmWoNBontuDMPpn5Zq2ltlOOCZ9S1asJpI19RPpze7IFc2cQhtduh+gYp9oYaukk6zTpv8EMwIJnawmMFadME4B69JfCPpN6zXX97f00Z2Ven4SzskDjLBfl2wF5kfLdZiQqB6aXW1J2dJUdTbWlGw2JcPI7AiwmklGyn6I9GVh2gSHS4ca9MCyrXOtfz7fjUniZOpk584M/v4nHQ5w/AdsCQkTc9Pg7u00BXU+GCl7p1dOwmdu+qfhHXVs/lxReaPT9URFqqQegZaCKvtuNbvaYKAOGh3wBa3MdTY856Nu+V4/Dnc3cDzfFUn2q6xKW+LfsUKe36lWiWNOCUJx0mUSy6VGD2ZXMDL1dAybE3uA4o9Of/+CWFwD0ZgM3ECu6V8NMJzKliNM1PTe9m6XGF10t9MsNo20tPJ7r1bboEa3B/a+xF6DPWqe/7ib40bSXGLn7tqvr/vOJdtsTy13E+VcDRL1lsp8Tc1UKDyEJW8qA5+UCyaQ3aQ5QFrkZBVEaeYQR1Wq2dH3EKcqsd/9pTKoaDKxXo86XMRa5mVTU6fBO9RLUgVeepqSUY9o3jD0GJjgcH03m8GS4AR0vd1LmYZELzMFrEmv4WMjSdkfpLbNXUmFIw+/sYqhXOe3GTfl30ixSdaH43a4ttCjvBeRaLj0YvmAH2JRnJ1pnrd43BkSiryJhEyJ6X0AKQzrICyxkZLhIKGgxE5WajQqeL4qQ3VbltYOFqWvhntxak8xKMpX9C8m10EifFzQuXaiHuXmkkGnzthBAU+5TvNAJ8wW4w+OnBMtRvfpVFEBw94MIAcLMHzGeDRH8CqWGbgwCVT2R3oQwvorenxdloGvR9tPpwBYf9xfcBBxR+JMtWXfBj0AaPPBnL+3iKcm+7+W4lrUyUVgq3chcn8PK3rT2pOfDW/eD7nfaU/PNShnvQsdmXTBBQJBnB+oPBCkgfQgxi92mdA8EpM1C7fdsym2PC45xHURmsW/CHNqGyIWE7U9TjdYLkTQbruNOBVJpXBSuaO9z8NosqzXIa87vr3q7lzozAbHnYED7eLgrYlzcpgfozIuT8Jt9/YAzCvZ4kNL45Thv63iHZTTPPgy0p090H/R2LjHSfU40Msc/tP3ToLnQS+BNwomlA/h4u+2t0MwTrT4GAi8Gkfa3+Ws+AB4rKYK1duYdpidjFjh8QSuVZolYDxOfTCdu6yFv9M/8a2AoqgAt3d1SscWUaPj5T4b9naGgmFV/KPbwhf4hj2hmS/i0nNN0F0/rgM0LUdqr767Vd8xOuYCp//i4qmsR+4Op/kPgXAhnzqFUveD2mSkzNsSic4EJ9U+g71WLTCr3nrmZ5DVkq4oP0YmvtPlnd1wg7Kw9XVr0RH7Sahxz6ai3yD6+fzEah7sfpn7yLar31dQs1MXrfnA0Bh/vpaDD0jFng0RcvYDjDC0eyFEKR8dgs08zs/+/1rESfpAVAZGskM0HZU+lqy1FYewjyLro5ItwmTHOdxP97cl8sf/AWTBwpo=</source>
  </file>
  <file path="DataProviding/MongoPagination.php" generated-path="DataProviding.MongoPagination.html" hash="087bd5ec7c538d03ed1e37ff276e6724" package="Default">
    <docblock line="0">
      <description></description>
      <long-description></long-description>
      <tag name="package" line="0" description="Default"/>
    </docblock>
    <class final="false" abstract="false" namespace="" line="7" package="Default">
      <extends>\CPagination</extends>
      <name>MongoPagination</name>
      <full_name>\MongoPagination</full_name>
      <docblock line="7">
        <description>luuk. 2015</description>
        <long-description></long-description>
        <tag name="author" line="7" description="Eduard Maximovich" link="mailto:edward.vstock@gmail.com"/>
        <tag name="package" line="7" description="Default"/>
      </docblock>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="14" package="Default">
        <name>applyLimit</name>
        <full_name>\MongoPagination::applyLimit()</full_name>
        <docblock line="14">
          <description>Applies LIMIT and OFFSET to the specified query criteria.</description>
          <long-description></long-description>
          <tag name="param" line="14" description="&lt;p&gt;the query criteria that should be applied with the limit&lt;/p&gt;" type="\MongoDbCriteria" variable="$criteria">
            <type>\MongoDbCriteria</type>
          </tag>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$criteria</name>
          <default></default>
          <type>\MongoDbCriteria</type>
        </argument>
      </method>
    </class>
    <parse_markers>
      <error line="0" code="PPC:ERR-50000">No summary was found for this file</error>
    </parse_markers>
    <source>eJxVj81uwjAQhM/xU+yBQ0EiaSv1VEpTUZCQQFQqL7DYTrzCid3Y5keId29iChXHnf1mZnf0bpVlLBsMGAxAh7BN4fnx6aWbcgxemQamImAjYIkHqsyOuIKRFPtWSnfOG77NywpJp9xU49aWMa7ROViaujRfWFKNnkwN8uBlLRxM/jV2YizpqpO27cNaTdLBYr6crwFrAavZ7Hu6Bm/AKwnOSk4FSQE/QTZH4A152RCm0Z1bbLC6lH5uJn876F2pGHFvbCX04JQJWsBGAsYDBOzJq4hrqsh36RlLbNho4lCEmsdvOvi46ICHW0efJSeWJLd5OI4J8AY9r8gNx6X0F0v/9Z4zReHkPbiKUiTP7PwLBtaK1A==</source>
  </file>
  <file path="DataProviding/MongoSort.php" generated-path="DataProviding.MongoSort.html" hash="9ec4b6126fa6cbed9f6f61f519cec0b9" package="Default">
    <docblock line="0">
      <description></description>
      <long-description></long-description>
      <tag name="package" line="0" description="Default"/>
    </docblock>
    <class final="false" abstract="false" namespace="" line="7" package="Default">
      <extends>\CSort</extends>
      <name>MongoSort</name>
      <full_name>\MongoSort</full_name>
      <docblock line="7">
        <description>luuk. 2015</description>
        <long-description></long-description>
        <tag name="author" line="7" description="Eduard Maximovich" link="mailto:edward.vstock@gmail.com"/>
        <tag name="package" line="7" description="Default"/>
      </docblock>
      <constant namespace="" line="14" package="Default">
        <name>SORT_ASC</name>
        <full_name>\MongoSort::SORT_ASC</full_name>
        <value>\MongoDbCriteria::SORT_ASC</value>
        <docblock line="14">
          <description>Sort ascending</description>
          <long-description></long-description>
          <tag name="since" line="14" description="1.1.10"/>
        </docblock>
      </constant>
      <constant namespace="" line="20" package="Default">
        <name>SORT_DESC</name>
        <full_name>\MongoSort::SORT_DESC</full_name>
        <value>\MongoDbCriteria::SORT_DESC</value>
        <docblock line="20">
          <description>Sort descending</description>
          <long-description></long-description>
          <tag name="since" line="20" description="1.1.10"/>
        </docblock>
      </constant>
      <property static="false" visibility="public" namespace="" line="22" package="Default">
        <name>$descTag</name>
        <full_name>\MongoSort::descTag</full_name>
        <default>\MongoDbCriteria::SORT_DESC</default>
        <docblock line="22">
          <description></description>
          <long-description></long-description>
        </docblock>
      </property>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="31" package="Default">
        <name>applyOrder</name>
        <full_name>\MongoSort::applyOrder()</full_name>
        <docblock line="31">
          <description>Modifies the query criteria by changing its {@link CDbCriteria::order} property.</description>
          <long-description>This method will use \directions to determine which columns need to be sorted.
They will be put in the ORDER BY clause. If the criteria already has non-empty \CDbCriteria::order value,
the new value will be appended to it.</long-description>
          <tag name="param" line="31" description="&lt;p&gt;the query criteria&lt;/p&gt;" type="\MongoDbCriteria" variable="$criteria">
            <type>\MongoDbCriteria</type>
          </tag>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$criteria</name>
          <default></default>
          <type>\MongoDbCriteria</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="56" package="Default">
        <name>getOrderBy</name>
        <full_name>\MongoSort::getOrderBy()</full_name>
        <docblock line="56">
          <description></description>
          <long-description></long-description>
          <tag name="param" line="56" description="&lt;p&gt;the query criteria&lt;/p&gt;" type="\MongoDbCriteria" variable="$criteria">
            <type>\MongoDbCriteria</type>
          </tag>
          <tag name="return" line="56" description="the order-by columns represented by this sort object.&#10;This can be put in the ORDER BY clause of a SQL statement." type="string">
            <type>string</type>
          </tag>
          <tag name="since" line="56" description="1.1.0"/>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$criteria</name>
          <default>null</default>
          <type>\MongoDbCriteria</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="protected" namespace="" line="70" package="Default">
        <name>getModel</name>
        <full_name>\MongoSort::getModel()</full_name>
        <docblock line="70">
          <description>Given active record class name returns new model instance.</description>
          <long-description></long-description>
          <tag name="param" line="70" description="&lt;p&gt;active record class name.&lt;/p&gt;" type="string" variable="$className">
            <type>string</type>
          </tag>
          <tag name="return" line="70" description="active record model instance." type="\MongoRecord">
            <type>\MongoRecord</type>
          </tag>
          <tag name="since" line="70" description="1.1.14"/>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$className</name>
          <default></default>
          <type>string</type>
        </argument>
      </method>
    </class>
    <parse_markers>
      <error line="0" code="PPC:ERR-50000">No summary was found for this file</error>
      <error line="56" code="PPC:ERR-50008">No summary for method getOrderBy()</error>
      <error line="22" code="PPC:ERR-50007">No summary for property $descTag</error>
    </parse_markers>
    <source>eJydVE1P20AQPce/YipFJCDiQNVe+GragFClUlRAlSqE0MaeJFvWu+7uOiFCObSX9udwqYpUVf0Lzj/q7NoJAQoVVQ6xZ3fevHnzxhsv0n4aBM2lpQCWQGTZWQhPV1afu7cWy2xfadiJM6Zj2GPnPFEDHvVhA+MhhcKBsSo6a/USxkUYqWSL0ppBJJgxsKdkTx0qbQHPLcrYQNu9BRdBUHHlKlTBHzMT0TGXPR9qGS4jhNWQfisu0gwqkZLGwuH+wdHpy8M2bBbY25225hY1Z2tr07P12+AxPgZ9e+cBeHfo8NOsI3gEVQd9xHr/vD/ls6di3uVowPYRPmWoRxCVGdCh5z6TPeIJ3Bq4aAkuz6A9D6p0jHoMqVYpajsKPehRnxtIkOYUw5ALAZnBaXbMNUaWU3tjsIqkIKCES4Rh3w0xUiJLpAGJGLvzDoIhyTCeIuOogKSDNLPApWe+f7C9cwCvPgCNmYqF8Lrr47NemNDI4hH0GWEr2cAktaOHOhowkeGyL+qAJA6L0Kw6S1OaYcGS24JeK2WaJbelh+qMxl2Vy3mX8+tm0ovj0MVo31Gpz7IXg8pFUKnwLtSfcGPQ1qunuztHx1VLeje2nE7vmT5ZXAR3raLRZlqu0+OYBl6pWuqZfIHnqVAx1mthbRn+DuByquQKEdN9n3e8crJeli4r++jqySIsLMD0BTY3waDoXlu/pFJlWqshgdUoVvOUAAWZ4nGAzrx3EF1wHvK+gl6DqZSNLT/mV6N60Scp4TPov9AiyYTlblmdGOO5hfnPEUOrGAcYq90+uVueQsNtWWl6jalGg5Ls7pbPMfHuB9X5SEszt1wRkw9vAKguMDh894YKMlKTQMPbH5uVe7zXQ7s/VWfW1ibITIjSgs1m/jO/mnzLf+VX+XfIf+SX+e/J1/xy8nnyJb/yil1LtssHSI4m8AFSjxH1DcXnWLLERZwwxq9YQs4U1BKRJpae8bzqpXhVn/3WJd+HGt4Q3U/roLhzM+PegnPf5GdTnbSyNAYazrxUew6hfk2plOhu5bW15PZV763xH9nENsE=</source>
  </file>
  <file path="MongoRecord.php" generated-path="MongoRecord.html" hash="dea68341aeff3e0e7b49d5dce7b68dec" package="Default">
    <docblock line="0">
      <description></description>
      <long-description></long-description>
      <tag name="package" line="0" description="Default"/>
    </docblock>
    <class final="false" abstract="true" namespace="" line="16" package="Default">
      <extends>\CModel</extends>
      <name>MongoRecord</name>
      <full_name>\MongoRecord</full_name>
      <docblock line="16">
        <description>Description of MongoRecord</description>
        <long-description></long-description>
        <tag name="author" line="16" description="yohan"/>
        <tag name="author" line="16" description="Eduard Maximovich" link="mailto:edward.vstock@gmail.com"/>
        <tag name="package" line="16" description="Default"/>
      </docblock>
      <constant namespace="" line="19" package="Default">
        <name>BELONGS_TO</name>
        <full_name>\MongoRecord::BELONGS_TO</full_name>
        <value>'BelongsTo'</value>
        <docblock line="19">
          <description></description>
          <long-description></long-description>
        </docblock>
      </constant>
      <constant namespace="" line="20" package="Default">
        <name>HAS_ONE</name>
        <full_name>\MongoRecord::HAS_ONE</full_name>
        <value>'HasOne'</value>
        <docblock line="20">
          <description></description>
          <long-description></long-description>
        </docblock>
      </constant>
      <constant namespace="" line="21" package="Default">
        <name>HAS_MANY</name>
        <full_name>\MongoRecord::HAS_MANY</full_name>
        <value>'HasMany'</value>
        <docblock line="21">
          <description></description>
          <long-description></long-description>
        </docblock>
      </constant>
      <constant namespace="" line="22" package="Default">
        <name>HAS_RELATION_WITH</name>
        <full_name>\MongoRecord::HAS_RELATION_WITH</full_name>
        <value>'HasRelationWith'</value>
        <docblock line="22">
          <description></description>
          <long-description></long-description>
        </docblock>
      </constant>
      <constant namespace="" line="24" package="Default">
        <name>DATE_FORMAT</name>
        <full_name>\MongoRecord::DATE_FORMAT</full_name>
        <value>'d/m/Y H:i:s'</value>
        <docblock line="24">
          <description></description>
          <long-description></long-description>
        </docblock>
      </constant>
      <property static="true" visibility="private" namespace="" line="29" package="Default">
        <name>$_models</name>
        <full_name>\MongoRecord::_models</full_name>
        <default>array()</default>
        <docblock line="29">
          <description></description>
          <long-description></long-description>
          <tag name="var" line="29" description="&lt;p&gt;[]|static[]&lt;/p&gt;" type="$this" variable="$this">
            <type>$this</type>
          </tag>
        </docblock>
      </property>
      <property static="false" visibility="public" namespace="" line="33" package="Default">
        <name>$id</name>
        <full_name>\MongoRecord::id</full_name>
        <default></default>
        <docblock line="33">
          <description></description>
          <long-description></long-description>
          <tag name="var" line="33" description="" type="\MongoId" variable="">
            <type>\MongoId</type>
          </tag>
        </docblock>
      </property>
      <property static="false" visibility="public" namespace="" line="37" package="Default">
        <name>$safe</name>
        <full_name>\MongoRecord::safe</full_name>
        <default>true</default>
        <docblock line="37">
          <description></description>
          <long-description></long-description>
          <tag name="var" line="37" description="" type="boolean" variable="">
            <type>boolean</type>
          </tag>
        </docblock>
      </property>
      <property static="false" visibility="public" namespace="" line="41" package="Default">
        <name>$limit</name>
        <full_name>\MongoRecord::limit</full_name>
        <default>0</default>
        <docblock line="41">
          <description></description>
          <long-description></long-description>
          <tag name="var" line="41" description="" type="integer" variable="">
            <type>integer</type>
          </tag>
        </docblock>
      </property>
      <property static="false" visibility="public" namespace="" line="45" package="Default">
        <name>$skip</name>
        <full_name>\MongoRecord::skip</full_name>
        <default>0</default>
        <docblock line="45">
          <description></description>
          <long-description></long-description>
          <tag name="var" line="45" description="" type="integer" variable="">
            <type>integer</type>
          </tag>
        </docblock>
      </property>
      <property static="false" visibility="public" namespace="" line="49" package="Default">
        <name>$useCursor</name>
        <full_name>\MongoRecord::useCursor</full_name>
        <default>true</default>
        <docblock line="49">
          <description></description>
          <long-description></long-description>
          <tag name="var" line="49" description="" type="boolean" variable="">
            <type>boolean</type>
          </tag>
        </docblock>
      </property>
      <property static="false" visibility="protected" namespace="" line="54" package="Default">
        <name>$fsync</name>
        <full_name>\MongoRecord::fsync</full_name>
        <default>true</default>
        <docblock line="54">
          <description>Forces the mongod process to flush all pending writes from the storage layer to disk</description>
          <long-description></long-description>
          <tag name="var" line="54" description="" type="boolean" variable="">
            <type>boolean</type>
          </tag>
        </docblock>
      </property>
      <property static="false" visibility="private" namespace="" line="58" package="Default">
        <name>$db</name>
        <full_name>\MongoRecord::db</full_name>
        <default></default>
        <docblock line="58">
          <description></description>
          <long-description></long-description>
          <tag name="var" line="58" description="" type="\MongoDB" variable="">
            <type>\MongoDB</type>
          </tag>
        </docblock>
      </property>
      <property static="false" visibility="private" namespace="" line="62" package="Default">
        <name>$isNew</name>
        <full_name>\MongoRecord::isNew</full_name>
        <default></default>
        <docblock line="62">
          <description></description>
          <long-description></long-description>
          <tag name="var" line="62" description="" type="boolean" variable="">
            <type>boolean</type>
          </tag>
        </docblock>
      </property>
      <property static="false" visibility="private" namespace="" line="66" package="Default">
        <name>$criteria</name>
        <full_name>\MongoRecord::criteria</full_name>
        <default></default>
        <docblock line="66">
          <description></description>
          <long-description></long-description>
          <tag name="var" line="66" description="" type="\MongoDbCriteria" variable="">
            <type>\MongoDbCriteria</type>
          </tag>
        </docblock>
      </property>
      <property static="false" visibility="private" namespace="" line="70" package="Default">
        <name>$_attributes</name>
        <full_name>\MongoRecord::_attributes</full_name>
        <default>array()</default>
        <docblock line="70">
          <description></description>
          <long-description></long-description>
          <tag name="var" line="70" description="" type="array" variable="">
            <type>array</type>
          </tag>
        </docblock>
      </property>
      <property static="false" visibility="private" namespace="" line="75" package="Default">
        <name>$relations</name>
        <full_name>\MongoRecord::relations</full_name>
        <default>array()</default>
        <docblock line="75">
          <description>Loaded relations</description>
          <long-description></long-description>
          <tag name="var" line="75" description="" type="array&lt;mixed,\MongoRecord&gt;|array" variable="">
            <type>array&lt;mixed,\MongoRecord&gt;</type>
            <type>array</type>
          </tag>
        </docblock>
      </property>
      <property static="false" visibility="private" namespace="" line="80" package="Default">
        <name>$aggregation</name>
        <full_name>\MongoRecord::aggregation</full_name>
        <default></default>
        <docblock line="80">
          <description></description>
          <long-description></long-description>
          <tag name="var" line="80" description="" type="\MongoAggregation" variable="">
            <type>\MongoAggregation</type>
          </tag>
        </docblock>
      </property>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="85" package="Default">
        <name>__construct</name>
        <full_name>\MongoRecord::__construct()</full_name>
        <docblock line="85">
          <description></description>
          <long-description></long-description>
          <tag name="param" line="85" description="" type="string" variable="$arg">
            <type>string</type>
          </tag>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$arg</name>
          <default>'insert'</default>
          <type>string</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="108" package="Default">
        <name>init</name>
        <full_name>\MongoRecord::init()</full_name>
        <docblock line="108">
          <description>Use this instead of __construct()</description>
          <long-description></long-description>
          <tag name="param" line="108" description="&lt;p&gt;Constructor args&lt;/p&gt;" type="array" variable="$arguments">
            <type>array</type>
          </tag>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$arguments</name>
          <default>array()</default>
          <type>array</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="116" package="Default">
        <name>setIsNewRecord</name>
        <full_name>\MongoRecord::setIsNewRecord()</full_name>
        <docblock line="116">
          <description></description>
          <long-description></long-description>
          <tag name="param" line="116" description="&lt;p&gt;whether the record is new and should be inserted when calling {@link save}.&lt;/p&gt;" type="boolean" variable="$value">
            <type>boolean</type>
          </tag>
          <tag name="see" line="116" description="" link="\getIsNewRecord"/>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$value</name>
          <default></default>
          <type>boolean</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="protected" namespace="" line="127" package="Default">
        <name>afterConstruct</name>
        <full_name>\MongoRecord::afterConstruct()</full_name>
        <docblock line="127">
          <description>This method is invoked after a record instance is created by new operator.</description>
          <long-description>The default implementation raises the \onAfterConstruct event.
You may override this method to do postprocessing after record creation.
Make sure you call the parent implementation so that the event is raised properly.</long-description>
        </docblock>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="139" package="Default">
        <name>onAfterConstruct</name>
        <full_name>\MongoRecord::onAfterConstruct()</full_name>
        <docblock line="139">
          <description>This event is raised after the record instance is created by new operator.</description>
          <long-description></long-description>
          <tag name="param" line="139" description="&lt;p&gt;the event parameter&lt;/p&gt;" type="\CEvent" variable="$event">
            <type>\CEvent</type>
          </tag>
          <tag name="since" line="139" description="1.0.2"/>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$event</name>
          <default></default>
          <type>\CEvent</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="true" visibility="public" namespace="" line="156" package="Default">
        <name>validateModels</name>
        <full_name>\MongoRecord::validateModels()</full_name>
        <docblock line="156">
          <description>Validates one or several models and returns the results in JSON format.</description>
          <long-description>This is a helper method that simplifies the way of writing AJAX validation code.</long-description>
          <tag name="param" line="156" description="" type="static|array&lt;mixed,static&gt;|\MongoRecord|array&lt;mixed,\MongoRecord&gt;" variable="$models">
            <type>static</type>
            <type>array&lt;mixed,static&gt;</type>
            <type>\MongoRecord</type>
            <type>array&lt;mixed,\MongoRecord&gt;</type>
          </tag>
          <tag name="param" line="156" description="&lt;p&gt;list of attributes that should be validated. Defaults to null,&#10;meaning any attribute listed in the applicable validation rules of the models should be&#10;validated. If this parameter is given as a list of attributes, only&#10;the listed attributes will be validated.&lt;/p&gt;" type="array" variable="$attributes">
            <type>array</type>
          </tag>
          <tag name="param" line="156" description="&lt;p&gt;whether to load the data from $_POST array in this method.&#10;If this is true, the model will be populated from &lt;code&gt;$_POST[ModelClass]&lt;/code&gt;.&lt;/p&gt;" type="boolean" variable="$loadInput">
            <type>boolean</type>
          </tag>
          <tag name="return" line="156" description="the JSON representation of the validation error messages." type="string">
            <type>string</type>
          </tag>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$models</name>
          <default></default>
          <type>static|array&lt;mixed,static&gt;|\MongoRecord|array&lt;mixed,\MongoRecord&gt;</type>
        </argument>
        <argument line="0" by_reference="false">
          <name>$attributes</name>
          <default>null</default>
          <type>array</type>
        </argument>
        <argument line="0" by_reference="false">
          <name>$loadInput</name>
          <default>true</default>
          <type>boolean</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="181" package="Default">
        <name>__get</name>
        <full_name>\MongoRecord::__get()</full_name>
        <docblock line="181">
          <description>PHP getter magic method.</description>
          <long-description>This method is overridden so that AR attributes can be accessed like properties.</long-description>
          <tag name="param" line="181" description="&lt;p&gt;property name&lt;/p&gt;" type="string" variable="$name">
            <type>string</type>
          </tag>
          <tag name="return" line="181" description="property value" type="mixed">
            <type>mixed</type>
          </tag>
          <tag name="see" line="181" description="" link="\getAttribute"/>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$name</name>
          <default></default>
          <type>string</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="209" package="Default">
        <name>__set</name>
        <full_name>\MongoRecord::__set()</full_name>
        <docblock line="209">
          <description>PHP setter magic method.</description>
          <long-description>This method is overridden so that AR attributes can be accessed like properties.</long-description>
          <tag name="param" line="209" description="&lt;p&gt;property name&lt;/p&gt;" type="string" variable="$name">
            <type>string</type>
          </tag>
          <tag name="param" line="209" description="&lt;p&gt;property value&lt;/p&gt;" type="mixed" variable="$value">
            <type>mixed</type>
          </tag>
          <tag name="return" line="209" description="" type="mixed|void">
            <type>mixed</type>
            <type>void</type>
          </tag>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$name</name>
          <default></default>
          <type>string</type>
        </argument>
        <argument line="0" by_reference="false">
          <name>$value</name>
          <default></default>
          <type>mixed</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="219" package="Default">
        <name>relations</name>
        <full_name>\MongoRecord::relations()</full_name>
        <docblock line="219">
          <description></description>
          <long-description></long-description>
          <tag name="return" line="219" description="" type="array">
            <type>array</type>
          </tag>
        </docblock>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="232" package="Default">
        <name>getRelated</name>
        <full_name>\MongoRecord::getRelated()</full_name>
        <docblock line="232">
          <description>Связи по ObjectId соединяются только через строки!</description>
          <long-description></long-description>
          <tag name="param" line="232" description="" type="string" variable="$name">
            <type>string</type>
          </tag>
          <tag name="return" line="232" description="" type="\MongoRecord|array&lt;mixed,\MongoRecord&gt;|boolean">
            <type>\MongoRecord</type>
            <type>array&lt;mixed,\MongoRecord&gt;</type>
            <type>boolean</type>
          </tag>
          <tag name="throws" line="232" description="" type="\CDbException">
            <type>\CDbException</type>
          </tag>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$name</name>
          <default></default>
          <type>string</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="true" visibility="public" namespace="" line="306" package="Default">
        <name>model</name>
        <full_name>\MongoRecord::model()</full_name>
        <docblock line="306">
          <description></description>
          <long-description></long-description>
          <tag name="param" line="306" description="" type="string" variable="$className">
            <type>string</type>
          </tag>
          <tag name="return" line="306" description="" type="\MongoRecord">
            <type>\MongoRecord</type>
          </tag>
          <tag name="fluent" description="This method is part of a fluent interface and will return the same instance"/>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$className</name>
          <default>__CLASS__</default>
          <type>string</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="323" package="Default">
        <name>find</name>
        <full_name>\MongoRecord::find()</full_name>
        <docblock line="323">
          <description></description>
          <long-description></long-description>
          <tag name="param" line="323" description="" type="\MongoDbCriteria|array|null" variable="$query">
            <type>\MongoDbCriteria</type>
            <type>array</type>
            <type>null</type>
          </tag>
          <tag name="param" line="323" description="" type="boolean" variable="$mergeCriteria">
            <type>boolean</type>
          </tag>
          <tag name="return" line="323" description="" type="$this|null">
            <type>\MongoRecord</type>
            <type>null</type>
          </tag>
          <tag name="fluent" description="This method is part of a fluent interface and will return the same instance"/>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$query</name>
          <default>null</default>
          <type>\MongoDbCriteria|array|null</type>
        </argument>
        <argument line="0" by_reference="false">
          <name>$mergeCriteria</name>
          <default>false</default>
          <type>boolean</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="365" package="Default">
        <name>getDbCriteria</name>
        <full_name>\MongoRecord::getDbCriteria()</full_name>
        <docblock line="365">
          <description></description>
          <long-description></long-description>
          <tag name="return" line="365" description="" type="\MongoDbCriteria">
            <type>\MongoDbCriteria</type>
          </tag>
        </docblock>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="377" package="Default">
        <name>getCollection</name>
        <full_name>\MongoRecord::getCollection()</full_name>
        <docblock line="377">
          <description></description>
          <long-description></long-description>
          <tag name="return" line="377" description="" type="\MongoCollection">
            <type>\MongoCollection</type>
          </tag>
        </docblock>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="385" package="Default">
        <name>getDbConnection</name>
        <full_name>\MongoRecord::getDbConnection()</full_name>
        <docblock line="385">
          <description></description>
          <long-description></long-description>
          <tag name="return" line="385" description="" type="\MongoDB">
            <type>\MongoDB</type>
          </tag>
        </docblock>
      </method>
      <method final="false" abstract="true" static="false" visibility="public" namespace="" line="404" package="Default">
        <name>getCollectionName</name>
        <full_name>\MongoRecord::getCollectionName()</full_name>
        <docblock line="404">
          <description>Collection name</description>
          <long-description></long-description>
          <tag name="return" line="404" description="" type="mixed">
            <type>mixed</type>
          </tag>
        </docblock>
      </method>
      <method final="false" abstract="false" static="false" visibility="protected" namespace="" line="412" package="Default">
        <name>afterFind</name>
        <full_name>\MongoRecord::afterFind()</full_name>
        <docblock line="412">
          <description>This method is invoked after each record is instantiated by a find method.</description>
          <long-description>The default implementation raises the \onAfterFind event.
You may override this method to do postprocessing after each newly found record is instantiated.
Make sure you call the parent implementation so that the event is raised properly.</long-description>
        </docblock>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="424" package="Default">
        <name>onAfterFind</name>
        <full_name>\MongoRecord::onAfterFind()</full_name>
        <docblock line="424">
          <description>This event is raised after the record is instantiated by a find method.</description>
          <long-description></long-description>
          <tag name="param" line="424" description="&lt;p&gt;the event parameter&lt;/p&gt;" type="\CEvent" variable="$event">
            <type>\CEvent</type>
          </tag>
          <tag name="since" line="424" description="1.0.2"/>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$event</name>
          <default></default>
          <type>\CEvent</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="protected" namespace="" line="441" package="Default">
        <name>instantiate</name>
        <full_name>\MongoRecord::instantiate()</full_name>
        <docblock line="441">
          <description>Creates an active record instance.</description>
          <long-description>This method is called by \populateRecord and \populateRecords.
You may override this method if the instance being created
depends the attributes that are to be populated to the record.
For example, by creating a record based on the value of a column,
you may implement the so-called single-table inheritance mapping.</long-description>
          <tag name="param" line="441" description="&lt;p&gt;list of attribute values for the active records.&lt;/p&gt;" type="array" variable="$document">
            <type>array</type>
          </tag>
          <tag name="return" line="441" description="the active record" type="\CActiveRecord">
            <type>\CActiveRecord</type>
          </tag>
          <tag name="since" line="441" description="1.0.2"/>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$document</name>
          <default></default>
          <type>array</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="470" package="Default">
        <name>findAll</name>
        <full_name>\MongoRecord::findAll()</full_name>
        <docblock line="470">
          <description></description>
          <long-description></long-description>
          <tag name="param" line="470" description="" type="\MongoDbCriteria|array|null" variable="$query">
            <type>\MongoDbCriteria</type>
            <type>array</type>
            <type>null</type>
          </tag>
          <tag name="return" line="470" description="" type="array&lt;mixed,$this&gt;">
            <type>array&lt;mixed,$this&gt;</type>
          </tag>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$query</name>
          <default>null</default>
          <type>\MongoDbCriteria|array|null</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="protected" namespace="" line="495" package="Default">
        <name>populateRecords</name>
        <full_name>\MongoRecord::populateRecords()</full_name>
        <docblock line="495">
          <description></description>
          <long-description></long-description>
          <tag name="param" line="495" description="" type="\MongoCursor" variable="$documents">
            <type>\MongoCursor</type>
          </tag>
          <tag name="return" line="495" description="" type="array">
            <type>array</type>
          </tag>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$documents</name>
          <default></default>
          <type>\MongoCursor</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="513" package="Default">
        <name>setAttribute</name>
        <full_name>\MongoRecord::setAttribute()</full_name>
        <docblock line="513">
          <description>Sets the named attribute value.</description>
          <long-description>You may also use $this-&gt;AttributeName to set the attribute value.</long-description>
          <tag name="param" line="513" description="&lt;p&gt;the attribute name&lt;/p&gt;" type="string" variable="$name">
            <type>string</type>
          </tag>
          <tag name="param" line="513" description="&lt;p&gt;the attribute value.&lt;/p&gt;" type="mixed" variable="$value">
            <type>mixed</type>
          </tag>
          <tag name="return" line="513" description="whether the attribute exists and the assignment is conducted successfully" type="boolean">
            <type>boolean</type>
          </tag>
          <tag name="see" line="513" description="" link="\hasAttribute"/>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$name</name>
          <default></default>
          <type>string</type>
        </argument>
        <argument line="0" by_reference="false">
          <name>$value</name>
          <default></default>
          <type>mixed</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="529" package="Default">
        <name>getStringDate</name>
        <full_name>\MongoRecord::getStringDate()</full_name>
        <docblock line="529">
          <description></description>
          <long-description></long-description>
          <tag name="param" line="529" description="" type="string" variable="$field">
            <type>string</type>
          </tag>
          <tag name="param" line="529" description="" type="string" variable="$format">
            <type>string</type>
          </tag>
          <tag name="return" line="529" description="" type="string">
            <type>string</type>
          </tag>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$field</name>
          <default></default>
          <type>string</type>
        </argument>
        <argument line="0" by_reference="false">
          <name>$format</name>
          <default>self::DATE_FORMAT</default>
          <type>string</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="543" package="Default">
        <name>getFormattedDate</name>
        <full_name>\MongoRecord::getFormattedDate()</full_name>
        <docblock line="543">
          <description></description>
          <long-description></long-description>
          <tag name="param" line="543" description="" type="string|\MongoDate" variable="$field">
            <type>string</type>
            <type>\MongoDate</type>
          </tag>
          <tag name="return" line="543" description="" type="\DateTime|mixed">
            <type>\DateTime</type>
            <type>mixed</type>
          </tag>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$field</name>
          <default></default>
          <type>string|\MongoDate</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="571" package="Default">
        <name>distinct</name>
        <full_name>\MongoRecord::distinct()</full_name>
        <docblock line="571">
          <description></description>
          <long-description></long-description>
          <tag name="param" line="571" description="" type="" variable="$field"/>
          <tag name="param" line="571" description="" type="\MongoDbCriteria|array" variable="$query">
            <type>\MongoDbCriteria</type>
            <type>array</type>
          </tag>
          <tag name="return" line="571" description="" type="array&lt;mixed,mixed&gt;">
            <type>array&lt;mixed,mixed&gt;</type>
          </tag>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$field</name>
          <default></default>
          <type/>
        </argument>
        <argument line="0" by_reference="false">
          <name>$query</name>
          <default>null</default>
          <type>\MongoDbCriteria|array</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="593" package="Default">
        <name>setDbCriteria</name>
        <full_name>\MongoRecord::setDbCriteria()</full_name>
        <docblock line="593">
          <description></description>
          <long-description></long-description>
          <tag name="param" line="593" description="" type="\MongoDbCriteria|null" variable="$criteria">
            <type>\MongoDbCriteria</type>
            <type>null</type>
          </tag>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$criteria</name>
          <default>null</default>
          <type>\MongoDbCriteria|null</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="604" package="Default">
        <name>save</name>
        <full_name>\MongoRecord::save()</full_name>
        <docblock line="604">
          <description></description>
          <long-description></long-description>
          <tag name="param" line="604" description="" type="boolean|true" variable="$runValidation">
            <type>boolean</type>
            <type>true</type>
          </tag>
          <tag name="param" line="604" description="" type="null" variable="$attributes">
            <type>null</type>
          </tag>
          <tag name="return" line="604" description="" type="boolean">
            <type>boolean</type>
          </tag>
          <tag name="throws" line="604" description="" type="\CDbException">
            <type>\CDbException</type>
          </tag>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$runValidation</name>
          <default>true</default>
          <type>boolean|true</type>
        </argument>
        <argument line="0" by_reference="false">
          <name>$attributes</name>
          <default>null</default>
          <type>null</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="616" package="Default">
        <name>getIsNewRecord</name>
        <full_name>\MongoRecord::getIsNewRecord()</full_name>
        <docblock line="616">
          <description></description>
          <long-description></long-description>
          <tag name="return" line="616" description="" type="boolean">
            <type>boolean</type>
          </tag>
        </docblock>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="627" package="Default">
        <name>insert</name>
        <full_name>\MongoRecord::insert()</full_name>
        <docblock line="627">
          <description>Save document to database</description>
          <long-description></long-description>
          <tag name="param" line="627" description="" type="null" variable="$attributes">
            <type>null</type>
          </tag>
          <tag name="return" line="627" description="" type="boolean">
            <type>boolean</type>
          </tag>
          <tag name="throws" line="627" description="" type="\CDbException">
            <type>\CDbException</type>
          </tag>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$attributes</name>
          <default>null</default>
          <type>null</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="protected" namespace="" line="657" package="Default">
        <name>beforeSave</name>
        <full_name>\MongoRecord::beforeSave()</full_name>
        <docblock line="657">
          <description>This method is invoked before saving a record (after validation, if any).</description>
          <long-description>The default implementation raises the \onBeforeSave event.
You may override this method to do any preparation work for record saving.
Use \isNewRecord to determine whether the saving is
for inserting or updating record.
Make sure you call the parent implementation so that the event is raised properly.</long-description>
          <tag name="return" line="657" description="whether the saving should be executed. Defaults to true." type="boolean">
            <type>boolean</type>
          </tag>
        </docblock>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="673" package="Default">
        <name>onBeforeSave</name>
        <full_name>\MongoRecord::onBeforeSave()</full_name>
        <docblock line="673">
          <description>This event is raised before the record is saved.</description>
          <long-description></long-description>
          <tag name="param" line="673" description="&lt;p&gt;the event parameter&lt;/p&gt;" type="\CEvent" variable="$event">
            <type>\CEvent</type>
          </tag>
          <tag name="since" line="673" description="1.0.2"/>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$event</name>
          <default></default>
          <type>\CEvent</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="686" package="Default">
        <name>getAttributes</name>
        <full_name>\MongoRecord::getAttributes()</full_name>
        <docblock line="686">
          <description>Returns all attribute values.</description>
          <long-description></long-description>
          <tag name="param" line="686" description="&lt;p&gt;list of attributes whose value needs to be returned.&#10;Defaults to null, meaning all attributes as listed in {@link attributeNames} will be returned.&#10;If it is an array, only the attributes in the array will be returned.&lt;/p&gt;" type="array" variable="$names">
            <type>array</type>
          </tag>
          <tag name="param" line="686" description="" type="boolean" variable="$includeId">
            <type>boolean</type>
          </tag>
          <tag name="return" line="686" description="attribute values (name=&gt;value)." type="array">
            <type>array</type>
          </tag>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$names</name>
          <default>null</default>
          <type>array</type>
        </argument>
        <argument line="0" by_reference="false">
          <name>$includeId</name>
          <default>true</default>
          <type>boolean</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="protected" namespace="" line="704" package="Default">
        <name>afterSave</name>
        <full_name>\MongoRecord::afterSave()</full_name>
        <docblock line="704">
          <description>This method is invoked after saving a record successfully.</description>
          <long-description>The default implementation raises the \onAfterSave event.
You may override this method to do postprocessing after record saving.
Make sure you call the parent implementation so that the event is raised properly.</long-description>
        </docblock>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="716" package="Default">
        <name>onAfterSave</name>
        <full_name>\MongoRecord::onAfterSave()</full_name>
        <docblock line="716">
          <description>This event is raised after the record is saved.</description>
          <long-description></long-description>
          <tag name="param" line="716" description="&lt;p&gt;the event parameter&lt;/p&gt;" type="\CEvent" variable="$event">
            <type>\CEvent</type>
          </tag>
          <tag name="since" line="716" description="1.0.2"/>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$event</name>
          <default></default>
          <type>\CEvent</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="727" package="Default">
        <name>update</name>
        <full_name>\MongoRecord::update()</full_name>
        <docblock line="727">
          <description>Update record in database with data from document</description>
          <long-description></long-description>
          <tag name="param" line="727" description="" type="null" variable="$attributes">
            <type>null</type>
          </tag>
          <tag name="return" line="727" description="whether record is succesfully updated or not" type="boolean">
            <type>boolean</type>
          </tag>
          <tag name="throws" line="727" description="" type="\CDbException">
            <type>\CDbException</type>
          </tag>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$attributes</name>
          <default>null</default>
          <type>null</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="754" package="Default">
        <name>getPrimaryKey</name>
        <full_name>\MongoRecord::getPrimaryKey()</full_name>
        <docblock line="754">
          <description></description>
          <long-description></long-description>
          <tag name="return" line="754" description="" type="string">
            <type>string</type>
          </tag>
        </docblock>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="764" package="Default">
        <name>updateById</name>
        <full_name>\MongoRecord::updateById()</full_name>
        <docblock line="764">
          <description></description>
          <long-description></long-description>
          <tag name="param" line="764" description="" type="" variable="$id"/>
          <tag name="param" line="764" description="" type="array" variable="$values">
            <type>array</type>
          </tag>
          <tag name="return" line="764" description="" type="boolean">
            <type>boolean</type>
          </tag>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$id</name>
          <default></default>
          <type/>
        </argument>
        <argument line="0" by_reference="false">
          <name>$values</name>
          <default></default>
          <type>array</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="777" package="Default">
        <name>__isset</name>
        <full_name>\MongoRecord::__isset()</full_name>
        <docblock line="777">
          <description>Checks if a property value is null.</description>
          <long-description>This method overrides the parent implementation by checking
if the named attribute is null or not.</long-description>
          <tag name="param" line="777" description="&lt;p&gt;the property name or the event name&lt;/p&gt;" type="string" variable="$name">
            <type>string</type>
          </tag>
          <tag name="return" line="777" description="whether the property value is null" type="boolean">
            <type>boolean</type>
          </tag>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$name</name>
          <default></default>
          <type>string</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="791" package="Default">
        <name>getAttribute</name>
        <full_name>\MongoRecord::getAttribute()</full_name>
        <docblock line="791">
          <description></description>
          <long-description></long-description>
          <tag name="param" line="791" description="" type="string" variable="$name">
            <type>string</type>
          </tag>
          <tag name="param" line="791" description="" type="mixed" variable="$default">
            <type>mixed</type>
          </tag>
          <tag name="return" line="791" description="" type="mixed">
            <type>mixed</type>
          </tag>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$name</name>
          <default></default>
          <type>string</type>
        </argument>
        <argument line="0" by_reference="false">
          <name>$default</name>
          <default>null</default>
          <type>mixed</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="807" package="Default">
        <name>updateAll</name>
        <full_name>\MongoRecord::updateAll()</full_name>
        <docblock line="807">
          <description>Update record in database with data from document</description>
          <long-description></long-description>
          <tag name="param" line="807" description="" type="array|\MongoDbCriteria" variable="$criteria">
            <type>array</type>
            <type>\MongoDbCriteria</type>
          </tag>
          <tag name="param" line="807" description="" type="array" variable="$document">
            <type>array</type>
          </tag>
          <tag name="return" line="807" description="whether record is succesfully updated or not" type="boolean">
            <type>boolean</type>
          </tag>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$criteria</name>
          <default></default>
          <type>array|\MongoDbCriteria</type>
        </argument>
        <argument line="0" by_reference="false">
          <name>$document</name>
          <default></default>
          <type>array</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="842" package="Default">
        <name>saveAttributes</name>
        <full_name>\MongoRecord::saveAttributes()</full_name>
        <docblock line="842">
          <description>Merge attributes with document</description>
          <long-description></long-description>
          <tag name="param" line="842" description="" type="array" variable="$attributes">
            <type>array</type>
          </tag>
          <tag name="param" line="842" description="&lt;p&gt;Use TRUE only if u using criteria for update multiple rows without _id in criteria&lt;/p&gt;" type="boolean" variable="$multiple">
            <type>boolean</type>
          </tag>
          <tag name="return" line="842" description="" type="boolean">
            <type>boolean</type>
          </tag>
          <tag name="throws" line="842" description="" type="\CDbException">
            <type>\CDbException</type>
          </tag>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$attributes</name>
          <default>array()</default>
          <type>array</type>
        </argument>
        <argument line="0" by_reference="false">
          <name>$multiple</name>
          <default>false</default>
          <type>boolean</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="874" package="Default">
        <name>delete</name>
        <full_name>\MongoRecord::delete()</full_name>
        <docblock line="874">
          <description>Remove record from database</description>
          <long-description></long-description>
          <tag name="return" line="874" description="whether record is succesfully removed or not" type="boolean">
            <type>boolean</type>
          </tag>
          <tag name="throws" line="874" description="" type="\CDbException">
            <type>\CDbException</type>
          </tag>
        </docblock>
      </method>
      <method final="false" abstract="false" static="false" visibility="protected" namespace="" line="906" package="Default">
        <name>beforeDelete</name>
        <full_name>\MongoRecord::beforeDelete()</full_name>
        <docblock line="906">
          <description>This method is invoked before deleting a record.</description>
          <long-description>The default implementation raises the \onBeforeDelete event.
You may override this method to do any preparation work for record deletion.
Make sure you call the parent implementation so that the event is raised properly.</long-description>
          <tag name="return" line="906" description="whether the record should be deleted. Defaults to true." type="boolean">
            <type>boolean</type>
          </tag>
        </docblock>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="922" package="Default">
        <name>onBeforeDelete</name>
        <full_name>\MongoRecord::onBeforeDelete()</full_name>
        <docblock line="922">
          <description>This event is raised before the record is deleted.</description>
          <long-description></long-description>
          <tag name="param" line="922" description="&lt;p&gt;the event parameter&lt;/p&gt;" type="\CEvent" variable="$event">
            <type>\CEvent</type>
          </tag>
          <tag name="since" line="922" description="1.0.2"/>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$event</name>
          <default></default>
          <type>\CEvent</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="932" package="Default">
        <name>deleteById</name>
        <full_name>\MongoRecord::deleteById()</full_name>
        <docblock line="932">
          <description>Remove record with specific $id from database</description>
          <long-description></long-description>
          <tag name="param" line="932" description="&lt;p&gt;record id to remove&lt;/p&gt;" type="string" variable="$id">
            <type>string</type>
          </tag>
          <tag name="return" line="932" description="whether record is succesfully removed or not" type="boolean">
            <type>boolean</type>
          </tag>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$id</name>
          <default></default>
          <type>string</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="protected" namespace="" line="950" package="Default">
        <name>afterDelete</name>
        <full_name>\MongoRecord::afterDelete()</full_name>
        <docblock line="950">
          <description>This method is invoked after deleting a record.</description>
          <long-description>The default implementation raises the \onAfterDelete event.
You may override this method to do postprocessing after the record is deleted.
Make sure you call the parent implementation so that the event is raised properly.</long-description>
        </docblock>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="962" package="Default">
        <name>onAfterDelete</name>
        <full_name>\MongoRecord::onAfterDelete()</full_name>
        <docblock line="962">
          <description>This event is raised after the record is deleted.</description>
          <long-description></long-description>
          <tag name="param" line="962" description="&lt;p&gt;the event parameter&lt;/p&gt;" type="\CEvent" variable="$event">
            <type>\CEvent</type>
          </tag>
          <tag name="since" line="962" description="1.0.2"/>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$event</name>
          <default></default>
          <type>\CEvent</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="972" package="Default">
        <name>deleteAll</name>
        <full_name>\MongoRecord::deleteAll()</full_name>
        <docblock line="972">
          <description>Remove all record that match with criteria from database</description>
          <long-description></long-description>
          <tag name="param" line="972" description="&lt;p&gt;record criteria to remove&lt;/p&gt;" type="array" variable="$criteria">
            <type>array</type>
          </tag>
          <tag name="return" line="972" description="return number of deleted record" type="integer">
            <type>integer</type>
          </tag>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$criteria</name>
          <default></default>
          <type>array</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="987" package="Default">
        <name>refresh</name>
        <full_name>\MongoRecord::refresh()</full_name>
        <docblock line="987">
          <description>Refresh record by repull data from database</description>
          <long-description></long-description>
          <tag name="return" line="987" description="" type="boolean">
            <type>boolean</type>
          </tag>
        </docblock>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="1001" package="Default">
        <name>findById</name>
        <full_name>\MongoRecord::findById()</full_name>
        <docblock line="1001">
          <description></description>
          <long-description></long-description>
          <tag name="param" line="1001" description="" type="\MongoId|string" variable="$id">
            <type>\MongoId</type>
            <type>string</type>
          </tag>
          <tag name="return" line="1001" description="" type="\MongoRecord">
            <type>\MongoRecord</type>
          </tag>
          <tag name="fluent" description="This method is part of a fluent interface and will return the same instance"/>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$id</name>
          <default></default>
          <type>\MongoId|string</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="1010" package="Default">
        <name>count</name>
        <full_name>\MongoRecord::count()</full_name>
        <docblock line="1010">
          <description></description>
          <long-description></long-description>
          <tag name="param" line="1010" description="" type="\MongoDbCriteria|array|null" variable="$query">
            <type>\MongoDbCriteria</type>
            <type>array</type>
            <type>null</type>
          </tag>
          <tag name="return" line="1010" description="" type="integer">
            <type>integer</type>
          </tag>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$query</name>
          <default>null</default>
          <type>\MongoDbCriteria|array|null</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="1028" package="Default">
        <name>sort</name>
        <full_name>\MongoRecord::sort()</full_name>
        <docblock line="1028">
          <description></description>
          <long-description></long-description>
          <tag name="param" line="1028" description="" type="array" variable="$fields">
            <type>array</type>
          </tag>
          <tag name="see" line="1028" description="" link="\MongoDbCriteria::mergeOrderFields"/>
          <tag name="return" line="1028" description="" type="\MongoRecord">
            <type>\MongoRecord</type>
          </tag>
          <tag name="fluent" description="This method is part of a fluent interface and will return the same instance"/>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$fields</name>
          <default>array()</default>
          <type>array</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="1038" package="Default">
        <name>select</name>
        <full_name>\MongoRecord::select()</full_name>
        <docblock line="1038">
          <description></description>
          <long-description></long-description>
          <tag name="param" line="1038" description="&lt;p&gt;Array or field list with comma&lt;/p&gt;" type="array&lt;mixed,string&gt;|string" variable="$fields">
            <type>array&lt;mixed,string&gt;</type>
            <type>string</type>
          </tag>
          <tag name="return" line="1038" description="" type="\MongoRecord">
            <type>\MongoRecord</type>
          </tag>
          <tag name="fluent" description="This method is part of a fluent interface and will return the same instance"/>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$fields</name>
          <default>'*'</default>
          <type>array&lt;mixed,string&gt;|string</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="1051" package="Default">
        <name>limit</name>
        <full_name>\MongoRecord::limit()</full_name>
        <docblock line="1051">
          <description>Limit criteria</description>
          <long-description></long-description>
          <tag name="param" line="1051" description="" type="integer" variable="$limit">
            <type>integer</type>
          </tag>
          <tag name="return" line="1051" description="" type="\MongoRecord">
            <type>\MongoRecord</type>
          </tag>
          <tag name="fluent" description="This method is part of a fluent interface and will return the same instance"/>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$limit</name>
          <default>50</default>
          <type>integer</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="1066" package="Default">
        <name>exists</name>
        <full_name>\MongoRecord::exists()</full_name>
        <docblock line="1066">
          <description>Ищет наличие документа по  полю =&gt; значению</description>
          <long-description></long-description>
          <tag name="param" line="1066" description="" type="string" variable="$field">
            <type>string</type>
          </tag>
          <tag name="param" line="1066" description="" type="mixed" variable="$value">
            <type>mixed</type>
          </tag>
          <tag name="return" line="1066" description="" type="boolean">
            <type>boolean</type>
          </tag>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$field</name>
          <default></default>
          <type>string</type>
        </argument>
        <argument line="0" by_reference="false">
          <name>$value</name>
          <default></default>
          <type>mixed</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="1085" package="Default">
        <name>aggregate</name>
        <full_name>\MongoRecord::aggregate()</full_name>
        <docblock line="1085">
          <description>Aggregation framework</description>
          <long-description></long-description>
          <tag name="link" line="1085" description="http://php.net/manual/ru/mongocollection.aggregate.php" link="http://php.net/manual/ru/mongocollection.aggregate.php"/>
          <tag name="param" line="1085" description="" type="array" variable="$pipeline">
            <type>array</type>
          </tag>
          <tag name="param" line="1085" description="" type="array" variable="$op">
            <type>array</type>
          </tag>
          <tag name="param" line="1085" description="" type="array" variable="$pipelineOperators">
            <type>array</type>
          </tag>
          <tag name="return" line="1085" description="" type="array">
            <type>array</type>
          </tag>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$pipeline</name>
          <default></default>
          <type>array</type>
        </argument>
        <argument line="0" by_reference="false">
          <name>$op</name>
          <default>array()</default>
          <type>array</type>
        </argument>
        <argument line="0" by_reference="false">
          <name>$pipelineOperators</name>
          <default>array()</default>
          <type>array</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="1095" package="Default">
        <name>getAggregation</name>
        <full_name>\MongoRecord::getAggregation()</full_name>
        <docblock line="1095">
          <description>Билдер для аггрегации</description>
          <long-description></long-description>
          <tag name="see" line="1095" description="" link="\MongoAggregation"/>
          <tag name="return" line="1095" description="" type="\MongoAggregation">
            <type>\MongoAggregation</type>
          </tag>
        </docblock>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="1108" package="Default">
        <name>toArray</name>
        <full_name>\MongoRecord::toArray()</full_name>
        <docblock line="1108">
          <description>Return collection object as array</description>
          <long-description></long-description>
          <tag name="return" line="1108" description="" type="array">
            <type>array</type>
          </tag>
        </docblock>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="1119" package="Default">
        <name>cache</name>
        <full_name>\MongoRecord::cache()</full_name>
        <docblock line="1119">
          <description>This is dummy method.</description>
          <long-description></long-description>
          <tag name="return" line="1119" description="" type="\MongoRecord">
            <type>\MongoRecord</type>
          </tag>
          <tag name="fluent" description="This method is part of a fluent interface and will return the same instance"/>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$time</name>
          <default></default>
          <type/>
        </argument>
        <argument line="0" by_reference="false">
          <name>$dependency</name>
          <default>null</default>
          <type/>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="protected" namespace="" line="1134" package="Default">
        <name>beforeFind</name>
        <full_name>\MongoRecord::beforeFind()</full_name>
        <docblock line="1134">
          <description>This method is invoked before an AR finder executes a find call.</description>
          <long-description>The find calls include \find, \findAll, \findByPk,
\findAllByPk, \findByAttributes and \findAllByAttributes.
The default implementation raises the \onBeforeFind event.
If you override this method, make sure you call the parent implementation
so that the event is raised properly.</long-description>
          <tag name="since" line="1134" description="1.0.9"/>
        </docblock>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="1147" package="Default">
        <name>onBeforeFind</name>
        <full_name>\MongoRecord::onBeforeFind()</full_name>
        <docblock line="1147">
          <description>This event is raised before an AR finder performs a find call.</description>
          <long-description></long-description>
          <tag name="param" line="1147" description="&lt;p&gt;the event parameter&lt;/p&gt;" type="\CEvent" variable="$event">
            <type>\CEvent</type>
          </tag>
          <tag name="see" line="1147" description="" link="\beforeFind"/>
          <tag name="since" line="1147" description="1.0.9"/>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$event</name>
          <default></default>
          <type>\CEvent</type>
        </argument>
      </method>
      <property final="false" static="false" visibility="public" line="16">
        <name>$isNewRecord</name>
        <default/>
        <docblock>
          <description/>
          <long-description/>
          <tag name="var" description="" type="boolean" line="16">
            <type by_reference="false">boolean</type>
          </tag>
          <tag name="magic" line="16"/>
          <tag name="property" line="16" description="" type="boolean" variable="$isNewRecord">
            <type>boolean</type>
          </tag>
        </docblock>
      </property>
      <property final="false" static="false" visibility="public" line="16">
        <name>$primaryKey</name>
        <default/>
        <docblock>
          <description/>
          <long-description/>
          <tag name="var" description="" type="string" line="16">
            <type by_reference="false">string</type>
          </tag>
          <tag name="magic" line="16"/>
          <tag name="property" line="16" description="" type="string" variable="$primaryKey">
            <type>string</type>
          </tag>
        </docblock>
      </property>
      <property final="false" static="false" visibility="public" line="16">
        <name>$aggregation</name>
        <default/>
        <docblock>
          <description/>
          <long-description/>
          <tag name="var" description="" type="\MongoAggregation" line="16">
            <type by_reference="false">\MongoAggregation</type>
          </tag>
          <tag name="magic" line="16"/>
          <tag name="property" line="16" description="" type="\MongoAggregation" variable="$aggregation">
            <type>\MongoAggregation</type>
          </tag>
        </docblock>
      </property>
      <property final="false" static="false" visibility="public" line="16">
        <name>$collection</name>
        <default/>
        <docblock>
          <description/>
          <long-description/>
          <tag name="var" description="" type="\MongoCollection" line="16">
            <type by_reference="false">\MongoCollection</type>
          </tag>
          <tag name="magic" line="16"/>
          <tag name="property" line="16" description="" type="\MongoCollection" variable="$collection">
            <type>\MongoCollection</type>
          </tag>
        </docblock>
      </property>
      <property final="false" static="false" visibility="public" line="16">
        <name>$collectionName</name>
        <default/>
        <docblock>
          <description/>
          <long-description/>
          <tag name="var" description="" type="string" line="16">
            <type by_reference="false">string</type>
          </tag>
          <tag name="magic" line="16"/>
          <tag name="property" line="16" description="" type="string" variable="$collectionName">
            <type>string</type>
          </tag>
        </docblock>
      </property>
      <property final="false" static="false" visibility="public" line="16">
        <name>$dbCriteria</name>
        <default/>
        <docblock>
          <description/>
          <long-description/>
          <tag name="var" description="" type="\MongoDbCriteria" line="16">
            <type by_reference="false">\MongoDbCriteria</type>
          </tag>
          <tag name="magic" line="16"/>
          <tag name="property" line="16" description="" type="\MongoDbCriteria" variable="$dbCriteria">
            <type>\MongoDbCriteria</type>
          </tag>
        </docblock>
      </property>
    </class>
    <parse_markers>
      <error line="0" code="PPC:ERR-50000">No summary was found for this file</error>
      <error line="85" code="PPC:ERR-50008">No summary for method __construct()</error>
      <error line="116" code="PPC:ERR-50008">No summary for method setIsNewRecord()</error>
      <error line="219" code="PPC:ERR-50008">No summary for method relations()</error>
      <error line="306" code="PPC:ERR-50008">No summary for method model()</error>
      <error line="323" code="PPC:ERR-50008">No summary for method find()</error>
      <error line="365" code="PPC:ERR-50008">No summary for method getDbCriteria()</error>
      <error line="377" code="PPC:ERR-50008">No summary for method getCollection()</error>
      <error line="385" code="PPC:ERR-50008">No summary for method getDbConnection()</error>
      <error line="470" code="PPC:ERR-50008">No summary for method findAll()</error>
      <error line="495" code="PPC:ERR-50008">No summary for method populateRecords()</error>
      <error line="529" code="PPC:ERR-50008">No summary for method getStringDate()</error>
      <error line="543" code="PPC:ERR-50008">No summary for method getFormattedDate()</error>
      <error line="571" code="PPC:ERR-50008">No summary for method distinct()</error>
      <error line="593" code="PPC:ERR-50008">No summary for method setDbCriteria()</error>
      <error line="604" code="PPC:ERR-50008">No summary for method save()</error>
      <error line="616" code="PPC:ERR-50008">No summary for method getIsNewRecord()</error>
      <error line="754" code="PPC:ERR-50008">No summary for method getPrimaryKey()</error>
      <error line="764" code="PPC:ERR-50008">No summary for method updateById()</error>
      <error line="791" code="PPC:ERR-50008">No summary for method getAttribute()</error>
      <error line="1001" code="PPC:ERR-50008">No summary for method findById()</error>
      <error line="1010" code="PPC:ERR-50008">No summary for method count()</error>
      <error line="1028" code="PPC:ERR-50008">No summary for method sort()</error>
      <error line="1038" code="PPC:ERR-50008">No summary for method select()</error>
      <error line="1119" code="PPC:ERR-50015">Argument $time is missing from the Docblock of cache</error>
      <error line="1119" code="PPC:ERR-50015">Argument $dependency is missing from the Docblock of cache</error>
      <error line="33" code="PPC:ERR-50007">No summary for property $id</error>
      <error line="37" code="PPC:ERR-50007">No summary for property $safe</error>
      <error line="41" code="PPC:ERR-50007">No summary for property $limit</error>
      <error line="45" code="PPC:ERR-50007">No summary for property $skip</error>
      <error line="49" code="PPC:ERR-50007">No summary for property $useCursor</error>
      <error line="58" code="PPC:ERR-50007">No summary for property $db</error>
      <error line="62" code="PPC:ERR-50007">No summary for property $isNew</error>
      <error line="66" code="PPC:ERR-50007">No summary for property $criteria</error>
      <error line="70" code="PPC:ERR-50007">No summary for property $_attributes</error>
      <error line="80" code="PPC:ERR-50007">No summary for property $aggregation</error>
    </parse_markers>
    <source>eJzlPV1vHMeRz+SvaBlEdtdYLe0D7uGWFm2Kok9MJNEn0fYZDLEY7vSSY87ObGZmSe2JBBwfcMEBQYx7u5d7uH9gxBEsxHHyF5b/6Kqqv3t6lkuJsgMcYMjkdHd1dXV1fXfzgw8nJ5PV1fV3311l77IHvBwWyaRK8ozlI/Y4z47zp3yYFzG0YoePoml1khdslp9Emf1hJ55GRcweR8+TcX6WDE/YBzw+h0+9s7LKh6cfHY+jJO0N8/GmAjUp8gkvqhk7yvOUrSXlE36uJ7Oay6pIsmO2NimScVTMfsVnbjthuXV8XPDjiDBfi8wvga7beZryoeg51D+H5zTtT6IxDwB7cLRdJBUvkoitxfpn6Li+Gh0BlGhYsWEalaVNTMafVzyLS7b9OI95uvpidXVlmGdlxe7vPNp78s/PBvt77B5r3ecpDCr389aG6vBw69lg78kOtj6Myr2Mu02Pt558IdseR9nMbXy682hrf3fvyeDz3f2HstdTnhKdPk+qE+ituj/Y2t8ZfLz39PHWPnaM18frX7CH/aRfUidklxUkxllUsLXqJCnZweFFWQGo4cEhNq2vrsB+nUUVZ+IzWxuMcbElwDs43PBgEHF2YzVyepTiiCT2+yGreJ3KaMQBZlVMud87ySqvc5qMkwp6v3d91/I0mYR6BlCYlnx7WpRwDGp4fJwXQ16y6oSzMa4xZsA/8AU+5WyUTssTFqUpmwA7IMOdIwOVbFTkYxoDZ6eIjjlLoxkvcEiclKdhXIq8Ak7lMVsblbNs2EASwbT3vS0C1l20TNWLjmgYomF9b8xQfveHRUURzfzOg6iCg3c0RRp4bPIoj2JYXCH5tfQQEAcLmDAIV4+SUENLsCSIP9ySJ87YSVREYy0rouLY5YvRNBNiZjCgU1VMh1Ubu+GRSrISpEirs7ryYnVlJRkx2XLvHsumadph6+vIlLzIgD9mDFgsZkczNsknU1gLF+ttd1iUxYwOVhtAEayVglfTAjBdWblkcOA4Ak/KAVGGZul0GHWkk3t3s+TVlqa76LDhwYFVq95JllRtXNrgmFcA9LhsdzobVgcA92zIs6hIcgPMtO0aOd9GDnXGwv5Hw5P7/CQ6S/ICkBGfj/SHjg0tGgF9tjVpsenS2p9PS85INgGtKx7FqNLsrejYu0jUoU2cjnlWgWxW/XJk1uOyYW+JHNYwZDCxqZd1VsFDxSPQO2dROuXs/ITDIS/opBdCMwC2GT+nXS1P8mkKm86Z4BVgABiQsSEwBDLci4/gf6esjM74ZU/MUnLOjh0SN2Dt7YPAR/Ki2mdsh+WINo+0+0jWMWCfE8pJdpafAn60ISzSiwEKRtmQY5dhwaNK8DAuEHVoBKTtSXCcxXwUTdOKJeNJypGWQpkXUVJKASoXnGdbzr4Dk59BdwHpi3zKxrCR+RkviiSWDCAxRfmZwxEqKymEkYwCZ4kxYQnTCmCPo1MQwdOCg70zJboTHrCXMJ+PaJlDY1RRD0IIV03Yk8yH9aazXk1Y6x3xedmSC2I/TqJyB8E+BN5IedFu+XRoecfab28j3bcJhoApztJlYGd9/AWNbDZddmcl44tp2ZoAbEhErRyAS/5NEOb7vfd6/9DAuLVFCZAu6xLWYqF1KnUlFr60+CxKkzhCzZNnnMGhL6FbEaVMmi14JIVELCUlSmBX5H32y2d7T9goL8ZR1TNEhP8idsJToIdmQGSQEhknGSWSq8+RW0ek+ZEdt3659a/sTOCCCx7C7D1X3aA5pY2tC0v9XTiqkK0JzENSzqjZNAFzD+a3PgkstfSRyPC4B/4BnVEyXlBLdQn2GEQanaRsZsAQYI6cQquMJrDmYXSUcntxxTRFeo+kfUR01hMTbGvy3ZE4zJpnkMLHCewli5DU9ZV0YStTMgZoAomRtdLzBI60s8SgtE7B9tjNJtPKSOyc4UcCCwMjYbGtDT7Ze7YviUwL17JHAFZLgP9Q9XXNujUqSsHHAuQHuP+bAvABeQvb6E0cfrBODRJfwZfKEkGgxJIFnwCXagkl6WzRH2RkjsxZlmBklj33zEm7XR89RSTCAlSz2K+uw03CeOnaJBN2qDqg4tQo447k2x1jmwiQnQ5JMeMuyB/JcFuBc8bBRmCqN26++FGJP/oF/TUYu/2wGqf9vv4kRwkDh6SrwfQXv4CNAc3YluQ2gA4FShJ0zWKqd99YtXorwrUtSoke3lruboLy3sE9KdGyKy3SsnubILeoSaIiKHkgFwh+JpyE3VhCsnelc4haXIzVxpzkGLW5A/4cDkfZbn1Z4i8ZMlerwz5k1u9tOWWH9dk28le/7zV4EvWTh5+gNYIndRwdAyvZR8GzIKS+jrlRpFtP7aM6hIMIxyMaot6G05EmoJulL55I3vUt8gx5QPvr+JtzXMbJc62boZ3sHMeO0nvcaNcfI7cgYEtfK4CKpqSUugIbpaIlBlJfvaC2S2Oxi07CbieGFP0s9+iAhhwqeB7AekdiNxt4Hbp2knzYHnC/H4F2YS8A3u7UwHvwgaYUleCxJK2YwJtBDRLGWL9v74UasKr/vawbOsid5d8jd4pegjmloxDiUZuJL87ypMnUHwxKRZgucwx9y7i0BZrXl1zSUQSklxtmKF4HHDAoFaKOY+7haHGHQE2OOYAfDz2pMv/f+R+vvpl/P3/F5n+b/5XtHX0JpvRuzK5+O//r/OX8T/NX8x+vvrn6w9XXV7+9+oZdfQ2ff7j6/fzP0Pnqd/OXV19Br++hO3T4Ctr+PH91ByE37ZGzikZr60IFTNhH1UmRn5fs19sPjnaeD/nEDil4C6/xulSThIVSpxuO1qudJ7b1zEQ4hNrbNB86RpYIjsPtdLqrc2gm1c3iIB3B1Kcb5hgp1lH9dcjCFm0KceqOlldbQ92fTZBj1K8mHgsfcZ3JcfYrPusgImIKESFQkSSkCvgZXtypLQIDpP0ES0A/a4ekDdAOTCtGastEYA6fyvOkIpLbiMtVDqOSt0uejvp9E7Pt9C3ZeseRfy+slV0a0UesQsuxmaX9zvx/gEf/Buz57fyPwM/Ivj8C+wLXfwsM/i388i3yOx2Eq99LWTJkwMs/AOMDk8//ArjYc97bHCTxO1I0CsmoKXp3M4pj8JDihGZvQU9wk1r34J+2OAmd4DI2fDCw4EcYYW2/r9o0Ve2dubs5SjLgeDWwK+WL4DGH6Txay/C3S+iawrWmclnqp6E7kO+eS6nl6G6NCFM/iX8mkmNa4f8LzWu0XkDPrTQ1JF2Slk4WRhN1bagSCO4soCCMoGp35DYeCIpayKPMr3FLl7oddsGDMj0PNQ/RjHc3U80+/npVj2E+zaq2sATeb1ilDN/1Vxdt9ecFCGSt7VkF8hTjJvoLyiwyhd/p+GFn3+oUagox3bD8GetTIPyqs3roQj/xVTtNtNgFlipEjwckBoPtR1vPng0GllElJL/YcpX2OjCjDj0voLmj7xHAekTGQiQOJa8Qxkr3AUrN8KTqNF/apLgdb7UWgpff/Ri8Jjm1hww/QXRPT4sEzQXOy9Z+M+XFzA+5AEReHHM7oeTuEQ1uMKiElCO4JhjhwGPKmpWmlm1WSJuFrBtnkG1FCeAqAqrS5GaF2p6yIBvXxrZY7m7SJJh7lWDV2YzzoTOqLgP2Mt62hBr1kUINdqjL3LZnHIernQv4gSoCI7DAUEiZ/BssTn/ZZO9pSf4GK3vbS/O8xOsx/anQUubzyhdJ0u+n+XH7HeIb9i9InT57h/XAuytAn07yorIVNYXPumz7UX58zIt+/9HOZzuPBvtPt7Z3QGVRVrnnGLp0BjqtTiiesDz3LkkQgheihmm4Zea7CWJhplgOwsGhu3c32Dya+013TvtZiO4d18myE6Af0yBHJKtMLW5ylVDoEYDUGKLmqgUd9183ZPjrrqx9rmohBnMSg0tZxruzI5fesI1FuJv9bcbd5gEnBuGIjTzLDKOUxNfWwBBHkZbt+KFRj7b3F9LUmrRG1fiofpbvB4OMVOIhSKjNCEVlPQNWPI0neYa5ObIqrN/vMeL+aDLBxdMiZVNb8HJ8JDiX0LPGufttbMOnYFUmY27sw5aGKItljigfnlcYqMOEyjDPRskxKPmU99Qp0RwEve9Z+MstE5wTIIW9HVZJWDhKLPdHl3QtZCCx5XalyMJ0OcV1TPrfOrWUU43IpvGikzdPl6OUuJVMOaEL25fOwHSfUlI0hPrPlEEXwnDp5Dl2b8ibE6TbTJkvtbVvKV9Oiwmlyr1CEBMUaE6lE82asujbVAyA2XImUlJ+xUAwvo6MIUgimdYtc7qk5HuwqbxcgpsTkfjURQtHHNlZ1i3Q8JhPqCCTUtVeJhx4Fc+Dk5utcmtre6rSj/HnEbJ0F1ciSknw2CgSHEXIGHmmsrBTTulqkGrpdJyJXPpMrkMfDVEGmN+VJMKDmPK7FWXSk+wEdJ9Y0xjkMrQ5XCSz/aD6qTipniEXWJTkg9PS7S0r3eTy9hY1ygrWWu9GhqwfVN8uIeS0O0bFsvdQog7oZ3nwNuqKS4bhRf2p7QprT9g4u8bRXavVGK4a5zeJUYconA4oEuqnnXWlmoCC0l5F4TMTTrcyYBqcl/haq2XpnMmbEnfBYcqGEwr+0l6TX95nlUdYx115/7ZFuVp38gMOvm8fNnn4tg42RcIB/52iarYLb8vzJf0X5X6U/DoDTfklmvCUAZHDj6ZJGova3nbQn7qZ87L2G4AtuYJaD1pD5TW1DjtWBYJsFSYmNn3IAiNYX36VYYOyBj4EQH2D0QeHJuBgFr/AMQLAIPrLgCu3PIiOm0sK+zINntYHk4Jv3qa7hcxGHlfNSvQUjTnHZc2atyJdshDcdG5OgtYloz9lGKKppaFeupjGiCizFVhEgq6fPBVyyMGh2aOwl+jGVGmQt+hnvBL6EkVQ7OsUVyuDmMmxhFnNuWULT1SmaN87uteGEsqbu50XJs+b4coFqjovuxzXDBAJDrJAqAFs4eNsLI09PItT2sNySrn/EYirmSkiAbvzuiKSBan3m9WUSNrKLK+p2w25/CT4/Y2W9wUWBM5HCU/jYAMVPwaK0Zod22fU/oDYjuB2FRgdwrZuoSiexzoqR758TENgByxIxgul7paywE77iVbSisOxGwgnAtWWWNTOgU6vYO9FdBKFAQ/o6oBFMeXyKxwubM8yQKDgygQZPAce2i9+XVYxlQYCU+QYizsTJePCIHI+WSluIhJBrqtUgKo4yxsuRvisVeulU8bY+9KNabl9gxUErZYz5I43KIhvA8JoB2oCSf3j9EFDga7MJMJ193Yex6ttA3uBzAr8GTAYT9p1SA0Kon5+gqZTyGoiXmm0mmIQCmB5V+YkBcynxkzHsiaVHUsPhn3ldQ7NFiEDqRFYjZ2WSDI0Tb+66uQxG4yROtWcVC7RRgHxaqBUfdJhQFmKBORSlrKwkYeLA6uls+rarUNvV1333qZhU6jUZN4ukIKwhGn2ma4RtvsIdI0DUdOiN65/wssrbXdCWTAcqiu2FOIdb9DFhdrmYLVtMCLq3pRpk4msbSKOhqUFAU1t0TidBIt5nbJaqV5DId/6/UFb6DsIheLQ6g6eY4oBFZn28jF2F1URRhve7ubVqRTw19QFLjROEc+22osKZE5DqinsrspszDRTTvVBC71zlTIV2Cw47gpdGNllBy26JdmiWjkxgD4ocOR+YKyXSwfEwOr35VTiqNezP6JZ+yODweOd/Yd7DwYDhaqqz5Duvg4zWI3kDQl6Od8b43W+FYfCdBhR/ZrlRegtZWu67q+hWGONEw0fi8sBlNLjkqox18k8GYJ3+X51qctigidQBDhRsraInJpbCl3UI1E267xW8Pu+5rybRr/xOgt4m3h6CPp5XpzKahVCVCDe01cN5ZTWPfZLgoTh2nGSudf95KpFwQlBFVyDH+EXkjEJ1cqYCOPbCaYvdIMkmuYyEH/Oh9PaXSDkuQWRefv0LxOaN3tmYvNiDcKUE9Uvdlh+w4nfm/FtE6U2gpQ+oSQl/dHgIaljtEysX3KyG+xH1fbWgvr1FS64AGeRsyls/1RebEOe8qPDoZAy+pjBu2PnJ3mpgtsZ53EpQ+eCqoogtXtk5g6ZjQCFL8w9MnnA3Mjrpb455U6xO2IJ7VEkoy7iMpgf4VfX02hZYUhOaRLsTTqN+a7r04nhtbB6G8l0b1M4871mpW/rO0FZXbqk5/PuUQnBRM6NuUlleqtTo7oJVWkFfWKdPHW0t6rtDyHVIcG+Yi95QFU+bT2NY7T5PLYwCeprATuc8vpJz9cR+4uuB9si/ydPbS4vP/XaG1KbBOl2U5tvVdoZpJe87btQ1n1K9rvJS2prGc5/dWJd51QW9Y2saK0+LdoQLxMrC8WOWcAC6xpubHLXfY9Gk9t3JmrlF461J+zddmuWJFj6v++n9/CGExZigHRUSzjiwwhjukLMAsReS/PQNbb/jSz+sMG/lsS2OKuFL0Bifmg1901VEV6SdGu8LVdELG6BFyF3QNjs5D0kMVZYt9YAS/EBMD1s9jAwFQEyLAH5QG1kMyu3Q7i2Yo7a9TvxWXS8XF3oLfz9+AJBH/i62PAn+qknzwmulbg3BNqSOGC0CK28rDMuqH1/huySgGZzgEisJGuKb4I7VfC+lF5doPxoKZ5qYOg6KwMTe/wn5n8tFnRKOU748LQk58u7gEjnHYROvZZD6dVygS7E2ggELTlAVWf4aSQ5h5SUizNBzi1KJosZhLqp1XOF3Jzw8hovVMoUq3fvd8mrur5/UXc9zAVLe6KAdm68rOhkwaTR1FjUtsgg1QkpZXm5QUZHDQWluY6kyqVcR5Z6h1qEVaJym1pdVCw0hlYX1NS8uf5vFD3O5aIu8ytlrtGwAoZ16UGm+kMVuddXg7uRfB0mN0XZLkSr/H/LG7IhB9Twq4HwSsql3qtdM1+7wTIWIXofSz3Afq6h+tq4+jfWA3CsmLyuNLfuCqyRWX29NeJBrpkjxDekEM5tZYBP54EuWE5JoMA6lJfEiO6Em65sWdYQWSJS/hi3xH2mBU9w07mtm+POXSK5BgrR7T/9dEeEAWAFUzYtRR2g3I+RCrxxpkeRZY7z59MKLxlSFXLoZlItgr5k9iNs+dJ57VrYe5eWhP1sPH9VcmQnLDBnpSqPlqpecz7a90AO3CYrjvDCbbk0e2yxvpncWuCtT4hMpQ352/QOXk9ivqbQcEuq6kLccTvk4oOZrdeSE28oIjS7Hsos8FJOxxv4HJd+FHOcG49VaHsnE7a8ni4I1Gv76TFPeRWK1rw1r1zMuNArX3XSWn6BLeuxVk/hjbOVs7Li41581IuKnlP9a13zsA2QB3KwfVly8d0f/14GARAul3sGa5fGbn4glygIEJvuww5cbjtofTktK3x9V7tPQLDawTkMGi1+CZZzwczWo4qedvJCmtHy8adWfirLRp0vTN3TXlz5dYMkHe2MHaB9g1ycWNZtZ+MEhm/35caFPqQKEetUmTyRr5Epe9AkPRpzZWLEm2TL5Jw/X75MkeutZszcVV6bM5Nkbc6a2fqGrNRywofJSDxeHdJArseemNtTxOdCAC1ktWXVVaNSUhEttfoBmUrtG4acvDdzrpGoltkykOFSW4CKep+w/Fz1nU/1CJ2plXeEoRdOWFYsLmLfppzV7QjFLSPqbyVVteBU/eQpq5sIMosODWkrCe12E1dvWezYiC+ZvFpO6ODmFeouFmzTmExtkkHGoW2SP9Jv1h3168fy97AoSrKK6Svj4yMgJQgKZXeaW2CNksd9Lcd/EPQ6o2xoOS03sL6WFR5Zs+zIWrWHWGpSw9+jEQzWt3qPUEBPMJhthSGbHJMGEhYCpDpL1xnyunsrdPXFGPB3mmohgUJtefPDbA5emPHM847/NMH18e0mE9Suid6NL4ySdGgUeKbHuT3m6TfXwxCvJ71BnkUX3L3+SzfmNDWsQjy39KY34K6JCNiT1DycW7jqdoPpAy7eUqOdtGNgP6SUo+Lu0tzJ8cjV71MIeK+I8fqZ6boEu5VU7ingWw//rxi0A2/iWBOpsbUcYZi/xIGgP7RiXccpGYXY0fQTFzmoKksognw8Dryf1FhnTs+0mPW03m0tsyAT5T/A/VDXC+l8CVj4Dlk9Eeotkl6x82KrYt2od8Rfbll6LeJNM/3nXv7xvWUXItdAA8US6Ee1gsVLmP/31X/OX159zfDNuvkP81dXv5u/mr9k8z/hM6NX/z7/y/zl/Merr+ffiqdL6V98xQ4nmn+Po+g9ux9h5B9C/kLt/oh90W1ZTaKukKlLD87ffjDP0C26wUlEkveGdMaZaERvzeF3Sa3AK3OGhE3vy1k0pUXZf9xphCYYOv9iuWREn1TVpL++PjmZ9DJerY+jbBql68V0nRSf+RtOPfWHXHgP/+pVXVRMkgkHiCFbKV/Uf0/+zYMFlz29TdCYtD1QXTOhTAI0zWVLnGvkpZnNmgdm6AbA+spt/l/4KCOw8Murr5CTf7j6hgF3fzf/jh7S/Q549j+gxytPwHp/Tsd78Sbwx3YCWWjTKeBCWH+Up+FJIaeHUeY2WBMPCbwt5PzZn0C5LDOcxXLx5Cz+IQK160vxQZUL0akz6rTZi5Lpoosu6NQVMdZn+4zR542Ac4S+z3Q8nrnPjywhW4fR8ASDpIksDMCXM3g29EyV9XWCvlhgLg46Rhm+so0CB5+dEYXnpXo0Bb1X42/rTwiEamCVg40tl137N3BD3A/3Z5+cXornN9xuosHtarbDeZVEj7Da3yBGWnutZ3dEPnsoGNAF3295v56g3SDiaZzcf7oubLn82ztmkXVX37S9gacf4iBYFd7sDXDQDd1+zq0FN1KpIQLZ+BJPKP4YeGrncvX/AHkyeFY=</source>
  </file>
  <file path="Stubs/GeoPoint.php" generated-path="Stubs.GeoPoint.html" hash="0b910abba3925e8a982e16463d78120e" package="Default">
    <docblock line="0">
      <description></description>
      <long-description></long-description>
      <tag name="package" line="0" description="Default"/>
    </docblock>
    <class final="false" abstract="false" namespace="" line="7" package="Default">
      <extends/>
      <name>GeoPoint</name>
      <full_name>\GeoPoint</full_name>
      <docblock line="7">
        <description>luuk. 2015</description>
        <long-description></long-description>
        <tag name="author" line="7" description="Eduard Maximovich" link="mailto:edward.vstock@gmail.com"/>
        <tag name="package" line="7" description="Default"/>
      </docblock>
      <property static="false" visibility="private" namespace="" line="13" package="Default">
        <name>$latitude</name>
        <full_name>\GeoPoint::latitude</full_name>
        <default></default>
        <docblock line="13">
          <description></description>
          <long-description></long-description>
          <tag name="var" line="13" description="" type="double" variable="">
            <type>double</type>
          </tag>
        </docblock>
      </property>
      <property static="false" visibility="private" namespace="" line="18" package="Default">
        <name>$longitude</name>
        <full_name>\GeoPoint::longitude</full_name>
        <default></default>
        <docblock line="18">
          <description></description>
          <long-description></long-description>
          <tag name="var" line="18" description="" type="double" variable="">
            <type>double</type>
          </tag>
        </docblock>
      </property>
      <property static="false" visibility="private" namespace="" line="23" package="Default">
        <name>$minDistance</name>
        <full_name>\GeoPoint::minDistance</full_name>
        <default></default>
        <docblock line="23">
          <description></description>
          <long-description></long-description>
          <tag name="var" line="23" description="" type="integer" variable="">
            <type>integer</type>
          </tag>
        </docblock>
      </property>
      <property static="false" visibility="private" namespace="" line="28" package="Default">
        <name>$maxDistance</name>
        <full_name>\GeoPoint::maxDistance</full_name>
        <default></default>
        <docblock line="28">
          <description></description>
          <long-description></long-description>
          <tag name="var" line="28" description="" type="integer" variable="">
            <type>integer</type>
          </tag>
        </docblock>
      </property>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="36" package="Default">
        <name>__construct</name>
        <full_name>\GeoPoint::__construct()</full_name>
        <docblock line="36">
          <description></description>
          <long-description></long-description>
          <tag name="param" line="36" description="&lt;p&gt;Широта&lt;/p&gt;" type="double" variable="$latitude">
            <type>double</type>
          </tag>
          <tag name="param" line="36" description="&lt;p&gt;Долгота&lt;/p&gt;" type="double" variable="$longitude">
            <type>double</type>
          </tag>
          <tag name="param" line="36" description="&lt;p&gt;Минимальная дистанция в километрах&lt;/p&gt;" type="integer" variable="$minDistance">
            <type>integer</type>
          </tag>
          <tag name="param" line="36" description="&lt;p&gt;Максимальная дистанция в километрах&lt;/p&gt;" type="integer" variable="$maxDistance">
            <type>integer</type>
          </tag>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$latitude</name>
          <default></default>
          <type>double</type>
        </argument>
        <argument line="0" by_reference="false">
          <name>$longitude</name>
          <default></default>
          <type>double</type>
        </argument>
        <argument line="0" by_reference="false">
          <name>$minDistance</name>
          <default>null</default>
          <type>integer</type>
        </argument>
        <argument line="0" by_reference="false">
          <name>$maxDistance</name>
          <default>null</default>
          <type>integer</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="47" package="Default">
        <name>getMinDistance</name>
        <full_name>\GeoPoint::getMinDistance()</full_name>
        <docblock line="47">
          <description></description>
          <long-description></long-description>
          <tag name="return" line="47" description="" type="integer">
            <type>integer</type>
          </tag>
        </docblock>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="55" package="Default">
        <name>setMinDistance</name>
        <full_name>\GeoPoint::setMinDistance()</full_name>
        <docblock line="55">
          <description></description>
          <long-description></long-description>
          <tag name="param" line="55" description="" type="integer" variable="$minDistance">
            <type>integer</type>
          </tag>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$minDistance</name>
          <default></default>
          <type>integer</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="63" package="Default">
        <name>getMaxDistance</name>
        <full_name>\GeoPoint::getMaxDistance()</full_name>
        <docblock line="63">
          <description></description>
          <long-description></long-description>
          <tag name="return" line="63" description="" type="integer">
            <type>integer</type>
          </tag>
        </docblock>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="71" package="Default">
        <name>setMaxDistance</name>
        <full_name>\GeoPoint::setMaxDistance()</full_name>
        <docblock line="71">
          <description></description>
          <long-description></long-description>
          <tag name="param" line="71" description="" type="integer" variable="$maxDistance">
            <type>integer</type>
          </tag>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$maxDistance</name>
          <default></default>
          <type>integer</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="79" package="Default">
        <name>getLatitude</name>
        <full_name>\GeoPoint::getLatitude()</full_name>
        <docblock line="79">
          <description></description>
          <long-description></long-description>
          <tag name="return" line="79" description="" type="mixed">
            <type>mixed</type>
          </tag>
        </docblock>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="87" package="Default">
        <name>getLongitude</name>
        <full_name>\GeoPoint::getLongitude()</full_name>
        <docblock line="87">
          <description></description>
          <long-description></long-description>
          <tag name="return" line="87" description="" type="mixed">
            <type>mixed</type>
          </tag>
        </docblock>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="95" package="Default">
        <name>hasAllDistances</name>
        <full_name>\GeoPoint::hasAllDistances()</full_name>
        <docblock line="95">
          <description></description>
          <long-description></long-description>
          <tag name="return" line="95" description="" type="boolean">
            <type>boolean</type>
          </tag>
        </docblock>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="103" package="Default">
        <name>hasMaxDistance</name>
        <full_name>\GeoPoint::hasMaxDistance()</full_name>
        <docblock line="103">
          <description></description>
          <long-description></long-description>
          <tag name="return" line="103" description="" type="boolean">
            <type>boolean</type>
          </tag>
        </docblock>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="111" package="Default">
        <name>hasMinDistance</name>
        <full_name>\GeoPoint::hasMinDistance()</full_name>
        <docblock line="111">
          <description></description>
          <long-description></long-description>
          <tag name="return" line="111" description="" type="boolean">
            <type>boolean</type>
          </tag>
        </docblock>
      </method>
    </class>
    <parse_markers>
      <error line="0" code="PPC:ERR-50000">No summary was found for this file</error>
      <error line="36" code="PPC:ERR-50008">No summary for method __construct()</error>
      <error line="47" code="PPC:ERR-50008">No summary for method getMinDistance()</error>
      <error line="55" code="PPC:ERR-50008">No summary for method setMinDistance()</error>
      <error line="63" code="PPC:ERR-50008">No summary for method getMaxDistance()</error>
      <error line="71" code="PPC:ERR-50008">No summary for method setMaxDistance()</error>
      <error line="79" code="PPC:ERR-50008">No summary for method getLatitude()</error>
      <error line="87" code="PPC:ERR-50008">No summary for method getLongitude()</error>
      <error line="95" code="PPC:ERR-50008">No summary for method hasAllDistances()</error>
      <error line="103" code="PPC:ERR-50008">No summary for method hasMaxDistance()</error>
      <error line="111" code="PPC:ERR-50008">No summary for method hasMinDistance()</error>
      <error line="13" code="PPC:ERR-50007">No summary for property $latitude</error>
      <error line="18" code="PPC:ERR-50007">No summary for property $longitude</error>
      <error line="23" code="PPC:ERR-50007">No summary for property $minDistance</error>
      <error line="28" code="PPC:ERR-50007">No summary for property $maxDistance</error>
    </parse_markers>
    <source>eJylVN1q2zAYvbaeQoNSkpAl22BXa7oONnazwt6gqLIXi8pSsKQsUAprYbsa7GaXfYBdmv1Aado+w+c3mkycWHLsrM0uArZ8vu+c73xH2Xs5iScIDXs9hHuYG3MywM+ePH1evB0Qo2OZ4jehIWmID8mMJXLKaIz3ovCjPRpMlZb05GCcEMYHVCb7tmyIKCdK4beRfC+Z0OgUoaDoHxQtpyTFoTTHPCrehyiYpGxKdIR3ONFMmzB6cU+4FONmfMFZAydMvGZKE0HvByezRviEpCQp9VSCMfyAq/wT3OUXkDUCl1IxfIc7mMOvdaxV4cnEcAlXcGt/N5DBPP9qn7P8G4bfluu8qIbb/It9tkc/MVxb4Nz2voE/+YXVkuWf17tXUxXdM7jOz/+zf2GanZFR/MEIqpkU+OiISqF0aqjurCzqOyb0/TlHWBjO+768xWEXBacoCHZ0zNTj/ZXdIzcr1eeVySMvHCuAT+pHogJ5IvwgBGduFtJIm1S46akZMY70YcXRKYcpyzq2rrsurE7SnI0WQuUTuhW+kxudePiQlUebhmx3sjmiG4Z0CN2K2pAP3WTCZlHYPua7MnL1GReXvFsL6ZYcy9j+g8RJdxPLsZS8hSQm6hXnSydUjafsb0HeUvHurvvJDfVWCtoTw5Tdb2d9g64Ed7GPRot/iu1ktN5OX4ZzjVwZziXyZZyhv0S+fxw=</source>
  </file>
  <file path="Stubs/MongoAggregation.php" generated-path="Stubs.MongoAggregation.html" hash="339c35fc6643c2aaae96a7fb3b035bdb" package="Default">
    <docblock line="0">
      <description></description>
      <long-description></long-description>
      <tag name="package" line="0" description="Default"/>
    </docblock>
    <class final="false" abstract="false" namespace="" line="7" package="Default">
      <extends/>
      <name>MongoAggregation</name>
      <full_name>\MongoAggregation</full_name>
      <docblock line="7">
        <description>luuk. 2015</description>
        <long-description></long-description>
        <tag name="author" line="7" description="Eduard Maximovich" link="mailto:edward.vstock@gmail.com"/>
        <tag name="package" line="7" description="Default"/>
      </docblock>
      <property static="false" visibility="private" namespace="" line="13" package="Default">
        <name>$model</name>
        <full_name>\MongoAggregation::model</full_name>
        <default></default>
        <docblock line="13">
          <description></description>
          <long-description></long-description>
          <tag name="var" line="13" description="" type="\MongoRecord" variable="">
            <type>\MongoRecord</type>
          </tag>
        </docblock>
      </property>
      <property static="false" visibility="private" namespace="" line="15" package="Default">
        <name>$aggregationPipeline</name>
        <full_name>\MongoAggregation::aggregationPipeline</full_name>
        <default>array()</default>
        <docblock line="15">
          <description></description>
          <long-description></long-description>
        </docblock>
      </property>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="20" package="Default">
        <name>__construct</name>
        <full_name>\MongoAggregation::__construct()</full_name>
        <docblock line="20">
          <description></description>
          <long-description></long-description>
          <tag name="param" line="20" description="" type="\MongoRecord" variable="$mongoRecord">
            <type>\MongoRecord</type>
          </tag>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$mongoRecord</name>
          <default></default>
          <type>\MongoRecord</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="30" package="Default">
        <name>max</name>
        <full_name>\MongoAggregation::max()</full_name>
        <docblock line="30">
          <description>Fetch max value.</description>
          <long-description></long-description>
          <tag name="param" line="30" description="" type="string" variable="$field">
            <type>string</type>
          </tag>
          <tag name="return" line="30" description="Result value can be any type, including internal \MongoDate, \MongoId" type="mixed">
            <type>mixed</type>
          </tag>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$field</name>
          <default></default>
          <type>string</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="54" package="Default">
        <name>min</name>
        <full_name>\MongoAggregation::min()</full_name>
        <docblock line="54">
          <description>Fetch min value</description>
          <long-description></long-description>
          <tag name="param" line="54" description="" type="string" variable="$field">
            <type>string</type>
          </tag>
          <tag name="return" line="54" description="Result value can be any type, including internal \MongoDate, \MongoId" type="mixed">
            <type>mixed</type>
          </tag>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$field</name>
          <default></default>
          <type>string</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="78" package="Default">
        <name>avg</name>
        <full_name>\MongoAggregation::avg()</full_name>
        <docblock line="78">
          <description>Fetch average value</description>
          <long-description></long-description>
          <tag name="param" line="78" description="" type="string" variable="$field">
            <type>string</type>
          </tag>
          <tag name="return" line="78" description="Result value can be any type, including internal \MongoDate, \MongoId" type="mixed">
            <type>mixed</type>
          </tag>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$field</name>
          <default></default>
          <type>string</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="102" package="Default">
        <name>sum</name>
        <full_name>\MongoAggregation::sum()</full_name>
        <docblock line="102">
          <description>Fetch sum of values</description>
          <long-description></long-description>
          <tag name="param" line="102" description="" type="string" variable="$field">
            <type>string</type>
          </tag>
          <tag name="return" line="102" description="Result value can be any type, including internal \MongoDate, \MongoId" type="mixed">
            <type>mixed</type>
          </tag>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$field</name>
          <default></default>
          <type>string</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="125" package="Default">
        <name>group</name>
        <full_name>\MongoAggregation::group()</full_name>
        <docblock line="125">
          <description></description>
          <long-description></long-description>
          <tag name="param" line="125" description="" type="array" variable="$params">
            <type>array</type>
          </tag>
          <tag name="return" line="125" description="" type="\MongoAggregation">
            <type>\MongoAggregation</type>
          </tag>
          <tag name="fluent" description="This method is part of a fluent interface and will return the same instance"/>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$params</name>
          <default></default>
          <type>array</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="139" package="Default">
        <name>select</name>
        <full_name>\MongoAggregation::select()</full_name>
        <docblock line="139">
          <description>This is a $project operator in MongoDB</description>
          <long-description></long-description>
          <tag name="param" line="139" description="" type="array" variable="$params">
            <type>array</type>
          </tag>
          <tag name="return" line="139" description="" type="\MongoAggregation">
            <type>\MongoAggregation</type>
          </tag>
          <tag name="fluent" description="This method is part of a fluent interface and will return the same instance"/>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$params</name>
          <default></default>
          <type>array</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="152" package="Default">
        <name>match</name>
        <full_name>\MongoAggregation::match()</full_name>
        <docblock line="152">
          <description></description>
          <long-description></long-description>
          <tag name="param" line="152" description="" type="array" variable="$params">
            <type>array</type>
          </tag>
          <tag name="return" line="152" description="" type="\MongoAggregation">
            <type>\MongoAggregation</type>
          </tag>
          <tag name="fluent" description="This method is part of a fluent interface and will return the same instance"/>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$params</name>
          <default></default>
          <type>array</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="165" package="Default">
        <name>unwind</name>
        <full_name>\MongoAggregation::unwind()</full_name>
        <docblock line="165">
          <description></description>
          <long-description></long-description>
          <tag name="param" line="165" description="" type="" variable="$expression"/>
          <tag name="return" line="165" description="" type="\MongoAggregation">
            <type>\MongoAggregation</type>
          </tag>
          <tag name="fluent" description="This method is part of a fluent interface and will return the same instance"/>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$expression</name>
          <default></default>
          <type/>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="178" package="Default">
        <name>sort</name>
        <full_name>\MongoAggregation::sort()</full_name>
        <docblock line="178">
          <description></description>
          <long-description></long-description>
          <tag name="param" line="178" description="" type="array" variable="$fields">
            <type>array</type>
          </tag>
          <tag name="return" line="178" description="" type="\MongoAggregation">
            <type>\MongoAggregation</type>
          </tag>
          <tag name="fluent" description="This method is part of a fluent interface and will return the same instance"/>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$fields</name>
          <default></default>
          <type>array</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="191" package="Default">
        <name>limit</name>
        <full_name>\MongoAggregation::limit()</full_name>
        <docblock line="191">
          <description></description>
          <long-description></long-description>
          <tag name="param" line="191" description="" type="integer" variable="$limit">
            <type>integer</type>
          </tag>
          <tag name="return" line="191" description="" type="\MongoAggregation">
            <type>\MongoAggregation</type>
          </tag>
          <tag name="fluent" description="This method is part of a fluent interface and will return the same instance"/>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$limit</name>
          <default></default>
          <type>integer</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="205" package="Default">
        <name>aggregate</name>
        <full_name>\MongoAggregation::aggregate()</full_name>
        <docblock line="205">
          <description>Собирает и отправляет запрос
Вызывать после чейнинга методов выборки, группировки и тд</description>
          <long-description></long-description>
          <tag name="return" line="205" description="" type="array">
            <type>array</type>
          </tag>
        </docblock>
      </method>
    </class>
    <parse_markers>
      <error line="0" code="PPC:ERR-50000">No summary was found for this file</error>
      <error line="20" code="PPC:ERR-50008">No summary for method __construct()</error>
      <error line="125" code="PPC:ERR-50008">No summary for method group()</error>
      <error line="152" code="PPC:ERR-50008">No summary for method match()</error>
      <error line="165" code="PPC:ERR-50008">No summary for method unwind()</error>
      <error line="178" code="PPC:ERR-50008">No summary for method sort()</error>
      <error line="191" code="PPC:ERR-50008">No summary for method limit()</error>
      <error line="13" code="PPC:ERR-50007">No summary for property $model</error>
      <error line="15" code="PPC:ERR-50007">No summary for property $aggregationPipeline</error>
    </parse_markers>
    <source>eJzVV81u1DAQPidPMYcVm1TbLSBxWrr8I3FAQhXisqwqN3FTg+NETrJshZBKOXAACYk34A3aQkWh0L6C80aM7RTSwpZNe9mulE08nm/8zfhz7Fy/ka6lrrswN+fCHPCieN6Fq5evXNOtm6TI1xIJ98KCyBAekjGLkxEL1uA6DV+gqTvK8iR4fjOKCePdIIn7CFtwA06yDB4mIkpuRZGkEclZItyXruvocRwdekSk9ViiQSJDbVxwnVSyEckptOIkpLzn1izkT6RHLKWcCQqLMBj26lFTIkkMT2uBdai/RilWOAtgtRCBDgfLy0EislwWQe5Ngvqu89J1nFa+xrL5vqGHw9c9eq7zqsblPs2xUDEZw4jwgnbrBHEsJiJorTLKQ9shaV5IATEb0xCWaFbw3AIhIAJWKBCxDvl6SjvARMCLUAdgIqdSEF5lfBcL1ameH0xKFhl5duCjlKQdDbOpJTffj2h+J+GcGpjnz/ePZoB6A4Q55s9pt2KCibZhsf83/u7KHcmQIiMabwKKkOl4med3KnwkkyI1eBvRaS+zsA34Q5MoOO9UZmT+hHDrqYcdm8d2qw3dqpRD62pv5n/oa304bBU8lmU096psB217bw99uHQJJvQNLv+ve3DEauj7oKvpVBN5ujNqxYjlhPe/JcSEVcLMKIiJi6ogJuoKYmI2FGRZTamgyrmJgsiIShLR2VIRGUUXVEXIvKYibM2EiipW06noyLmJirIihmTViiGbFRUhqQuqImReUxG2ZkJFFauTKvJwbvzTEdNJqZIMkZKsQ8s0smOSMVWfMNmmtt4x7PFj2T/OiIOhPiW6J+amQpua9uqkdZwTlB+jCWsGBFEyeYYKgiTFF2qOJ2Pcmq1Wb58/u4xqdZ4jvYpd4wTPxdqsl3OQrq235pRbdJyizDL9dTEt4UK8YCL0atBGfC3cEv4T4gx1Nku8gToS+VsbFtqItoZb0hbchDCufWhxFrN8arbG27OgRjwNwhC1rxzTnoqs+qQO1LbaKzfUltotN0HtgTooN9Whseyo/fKDtX/FpjYelK8t8mP5Tn3Fa0dtlZvle1CHuk/tq10o36pd9U39VHt4fVZboH7oIDjUF7x2QO0gbhvdN9R3tdcB9bncKN9ggEPDBF20XXNB0Jdj9TOTOelw9HtzOvu2Nrngfu/U+ag+q8+8z/zvBHLqTvHqF+oZNWk=</source>
  </file>
  <file path="Stubs/MongoDbCriteria.php" generated-path="Stubs.MongoDbCriteria.html" hash="993de919ebaf0bea3b155cc87467d348" package="Default">
    <docblock line="0">
      <description></description>
      <long-description></long-description>
      <tag name="package" line="0" description="Default"/>
    </docblock>
    <class final="false" abstract="false" namespace="" line="10" package="Default">
      <extends>\CApplicationComponent</extends>
      <name>MongoDbCriteria</name>
      <full_name>\MongoDbCriteria</full_name>
      <docblock line="10">
        <description>luuk. 2015</description>
        <long-description></long-description>
        <tag name="author" line="10" description="Eduard Maximovich" link="mailto:edward.vstock@gmail.com"/>
        <tag name="package" line="10" description="Default"/>
      </docblock>
      <constant namespace="" line="13" package="Default">
        <name>GEO_TYPE_POINT</name>
        <full_name>\MongoDbCriteria::GEO_TYPE_POINT</full_name>
        <value>'Point'</value>
        <docblock line="13">
          <description></description>
          <long-description></long-description>
        </docblock>
      </constant>
      <constant namespace="" line="15" package="Default">
        <name>SORT_ASC</name>
        <full_name>\MongoDbCriteria::SORT_ASC</full_name>
        <value>1</value>
        <docblock line="15">
          <description></description>
          <long-description></long-description>
        </docblock>
      </constant>
      <constant namespace="" line="16" package="Default">
        <name>SORT_DESC</name>
        <full_name>\MongoDbCriteria::SORT_DESC</full_name>
        <value>-1</value>
        <docblock line="16">
          <description></description>
          <long-description></long-description>
        </docblock>
      </constant>
      <constant namespace="" line="18" package="Default">
        <name>BSON_TYPE_DOUBLE</name>
        <full_name>\MongoDbCriteria::BSON_TYPE_DOUBLE</full_name>
        <value>1</value>
        <docblock line="18">
          <description></description>
          <long-description></long-description>
        </docblock>
      </constant>
      <constant namespace="" line="19" package="Default">
        <name>BSON_TYPE_STRING</name>
        <full_name>\MongoDbCriteria::BSON_TYPE_STRING</full_name>
        <value>2</value>
        <docblock line="19">
          <description></description>
          <long-description></long-description>
        </docblock>
      </constant>
      <constant namespace="" line="20" package="Default">
        <name>BSON_TYPE_OBJECT</name>
        <full_name>\MongoDbCriteria::BSON_TYPE_OBJECT</full_name>
        <value>3</value>
        <docblock line="20">
          <description></description>
          <long-description></long-description>
        </docblock>
      </constant>
      <constant namespace="" line="21" package="Default">
        <name>BSON_TYPE_ARRAY</name>
        <full_name>\MongoDbCriteria::BSON_TYPE_ARRAY</full_name>
        <value>4</value>
        <docblock line="21">
          <description></description>
          <long-description></long-description>
        </docblock>
      </constant>
      <constant namespace="" line="22" package="Default">
        <name>BSON_TYPE_BINARY</name>
        <full_name>\MongoDbCriteria::BSON_TYPE_BINARY</full_name>
        <value>5</value>
        <docblock line="22">
          <description></description>
          <long-description></long-description>
        </docblock>
      </constant>
      <constant namespace="" line="24" package="Default">
        <name>BSON_TYPE_UNDEFINED</name>
        <full_name>\MongoDbCriteria::BSON_TYPE_UNDEFINED</full_name>
        <value>6</value>
        <docblock line="24">
          <description></description>
          <long-description></long-description>
          <tag name="deprecated" line="24" description=""/>
        </docblock>
      </constant>
      <constant namespace="" line="25" package="Default">
        <name>BSON_TYPE_OBJECT_ID</name>
        <full_name>\MongoDbCriteria::BSON_TYPE_OBJECT_ID</full_name>
        <value>7</value>
        <docblock line="25">
          <description></description>
          <long-description></long-description>
        </docblock>
      </constant>
      <constant namespace="" line="26" package="Default">
        <name>BSON_TYPE_BOOLEAN</name>
        <full_name>\MongoDbCriteria::BSON_TYPE_BOOLEAN</full_name>
        <value>8</value>
        <docblock line="26">
          <description></description>
          <long-description></long-description>
        </docblock>
      </constant>
      <constant namespace="" line="27" package="Default">
        <name>BSON_TYPE_DATE</name>
        <full_name>\MongoDbCriteria::BSON_TYPE_DATE</full_name>
        <value>9</value>
        <docblock line="27">
          <description></description>
          <long-description></long-description>
        </docblock>
      </constant>
      <constant namespace="" line="28" package="Default">
        <name>BSON_TYPE_NULL</name>
        <full_name>\MongoDbCriteria::BSON_TYPE_NULL</full_name>
        <value>10</value>
        <docblock line="28">
          <description></description>
          <long-description></long-description>
        </docblock>
      </constant>
      <constant namespace="" line="29" package="Default">
        <name>BSON_TYPE_REGEX</name>
        <full_name>\MongoDbCriteria::BSON_TYPE_REGEX</full_name>
        <value>11</value>
        <docblock line="29">
          <description></description>
          <long-description></long-description>
        </docblock>
      </constant>
      <constant namespace="" line="30" package="Default">
        <name>BSON_TYPE_JAVASCRIPT</name>
        <full_name>\MongoDbCriteria::BSON_TYPE_JAVASCRIPT</full_name>
        <value>13</value>
        <docblock line="30">
          <description></description>
          <long-description></long-description>
        </docblock>
      </constant>
      <constant namespace="" line="31" package="Default">
        <name>BSON_TYPE_SYMBOL</name>
        <full_name>\MongoDbCriteria::BSON_TYPE_SYMBOL</full_name>
        <value>14</value>
        <docblock line="31">
          <description></description>
          <long-description></long-description>
        </docblock>
      </constant>
      <constant namespace="" line="32" package="Default">
        <name>BSON_TYPE_JAVASCRIPT_WITH_SCOPE</name>
        <full_name>\MongoDbCriteria::BSON_TYPE_JAVASCRIPT_WITH_SCOPE</full_name>
        <value>15</value>
        <docblock line="32">
          <description></description>
          <long-description></long-description>
        </docblock>
      </constant>
      <constant namespace="" line="33" package="Default">
        <name>BSON_TYPE_INTEGER</name>
        <full_name>\MongoDbCriteria::BSON_TYPE_INTEGER</full_name>
        <value>16</value>
        <docblock line="33">
          <description></description>
          <long-description></long-description>
        </docblock>
      </constant>
      <constant namespace="" line="34" package="Default">
        <name>BSON_TYPE_TIMESTAMP</name>
        <full_name>\MongoDbCriteria::BSON_TYPE_TIMESTAMP</full_name>
        <value>17</value>
        <docblock line="34">
          <description></description>
          <long-description></long-description>
        </docblock>
      </constant>
      <constant namespace="" line="35" package="Default">
        <name>BSON_TYPE_LONG</name>
        <full_name>\MongoDbCriteria::BSON_TYPE_LONG</full_name>
        <value>18</value>
        <docblock line="35">
          <description></description>
          <long-description></long-description>
        </docblock>
      </constant>
      <constant namespace="" line="36" package="Default">
        <name>BSON_TYPE_MIN_KEY</name>
        <full_name>\MongoDbCriteria::BSON_TYPE_MIN_KEY</full_name>
        <value>255</value>
        <docblock line="36">
          <description></description>
          <long-description></long-description>
        </docblock>
      </constant>
      <constant namespace="" line="37" package="Default">
        <name>BSON_TYPE_MAX_KEY</name>
        <full_name>\MongoDbCriteria::BSON_TYPE_MAX_KEY</full_name>
        <value>127</value>
        <docblock line="37">
          <description></description>
          <long-description></long-description>
        </docblock>
      </constant>
      <property static="false" visibility="private" namespace="" line="42" package="Default">
        <name>$mongoOps</name>
        <full_name>\MongoDbCriteria::mongoOps</full_name>
        <default>array('=' =&gt; '$eq', '!=' =&gt; '$ne', '&lt;&gt;' =&gt; '$ne', '&lt;' =&gt; '$lt', '&lt;=' =&gt; '$lte', '&gt;' =&gt; '$gt', '&gt;=' =&gt; '$gte', 'asc' =&gt; 1, 'desc' =&gt; -1)</default>
        <docblock line="42">
          <description></description>
          <long-description></long-description>
          <tag name="var" line="42" description="" type="array" variable="">
            <type>array</type>
          </tag>
        </docblock>
      </property>
      <property static="false" visibility="private" namespace="" line="57" package="Default">
        <name>$query</name>
        <full_name>\MongoDbCriteria::query</full_name>
        <default>array('select' =&gt; array(), 'condition' =&gt; array(), 'limit' =&gt; -1, 'offset' =&gt; -1, 'order' =&gt; null, 'params' =&gt; array())</default>
        <docblock line="57">
          <description></description>
          <long-description></long-description>
          <tag name="var" line="57" description="" type="array&lt;mixed,string&gt;" variable="">
            <type>array&lt;mixed,string&gt;</type>
          </tag>
        </docblock>
      </property>
      <property static="false" visibility="private" namespace="" line="69" package="Default">
        <name>$cursor</name>
        <full_name>\MongoDbCriteria::cursor</full_name>
        <default>null</default>
        <docblock line="69">
          <description></description>
          <long-description></long-description>
          <tag name="var" line="69" description="" type="\MongoCursor|null" variable="">
            <type>\MongoCursor</type>
            <type>null</type>
          </tag>
        </docblock>
      </property>
      <property static="false" visibility="private" namespace="" line="74" package="Default">
        <name>$collection</name>
        <full_name>\MongoDbCriteria::collection</full_name>
        <default>null</default>
        <docblock line="74">
          <description></description>
          <long-description></long-description>
          <tag name="var" line="74" description="" type="\MongoCollection" variable="">
            <type>\MongoCollection</type>
          </tag>
        </docblock>
      </property>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="80" package="Default">
        <name>__construct</name>
        <full_name>\MongoDbCriteria::__construct()</full_name>
        <docblock line="80">
          <description>MongoDbCriteria constructor.</description>
          <long-description></long-description>
          <tag name="param" line="80" description="" type="array" variable="$forMergeCondition">
            <type>array</type>
          </tag>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$forMergeCondition</name>
          <default>array()</default>
          <type>array</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="89" package="Default">
        <name>mergeWithArray</name>
        <full_name>\MongoDbCriteria::mergeWithArray()</full_name>
        <docblock line="89">
          <description></description>
          <long-description></long-description>
          <tag name="param" line="89" description="" type="array" variable="$query">
            <type>array</type>
          </tag>
          <tag name="return" line="89" description="" type="\MongoDbCriteria">
            <type>\MongoDbCriteria</type>
          </tag>
          <tag name="fluent" description="This method is part of a fluent interface and will return the same instance"/>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$query</name>
          <default></default>
          <type>array</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="private" namespace="" line="97" package="Default">
        <name>checkTopLevelOperators</name>
        <full_name>\MongoDbCriteria::checkTopLevelOperators()</full_name>
        <docblock line="97">
          <description></description>
          <long-description></long-description>
        </docblock>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="127" package="Default">
        <name>getConditions</name>
        <full_name>\MongoDbCriteria::getConditions()</full_name>
        <docblock line="127">
          <description></description>
          <long-description></long-description>
          <tag name="param" line="127" description="" type="boolean" variable="$nullOnEmpty">
            <type>boolean</type>
          </tag>
          <tag name="return" line="127" description="" type="array&lt;mixed,\mixed&gt;">
            <type>array&lt;mixed,\mixed&gt;</type>
          </tag>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$nullOnEmpty</name>
          <default>false</default>
          <type>boolean</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="139" package="Default">
        <name>setCollection</name>
        <full_name>\MongoDbCriteria::setCollection()</full_name>
        <docblock line="139">
          <description></description>
          <long-description></long-description>
          <tag name="param" line="139" description="" type="\MongoCollection" variable="$collection">
            <type>\MongoCollection</type>
          </tag>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$collection</name>
          <default></default>
          <type>\MongoCollection</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="147" package="Default">
        <name>setCursor</name>
        <full_name>\MongoDbCriteria::setCursor()</full_name>
        <docblock line="147">
          <description></description>
          <long-description></long-description>
          <tag name="param" line="147" description="" type="\MongoCursor" variable="$cursor">
            <type>\MongoCursor</type>
          </tag>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$cursor</name>
          <default></default>
          <type>\MongoCursor</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="157" package="Default">
        <name>select</name>
        <full_name>\MongoDbCriteria::select()</full_name>
        <docblock line="157">
          <description>Можно указать строкой через запятую, можно массив строк передать</description>
          <long-description></long-description>
          <tag name="param" line="157" description="" type="string|array&lt;mixed,string&gt;" variable="$fields">
            <type>string</type>
            <type>array&lt;mixed,string&gt;</type>
          </tag>
          <tag name="return" line="157" description="" type="\MongoDbCriteria">
            <type>\MongoDbCriteria</type>
          </tag>
          <tag name="fluent" description="This method is part of a fluent interface and will return the same instance"/>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$fields</name>
          <default>'*'</default>
          <type>string|array&lt;mixed,string&gt;</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="190" package="Default">
        <name>mergeOrderFields</name>
        <full_name>\MongoDbCriteria::mergeOrderFields()</full_name>
        <docblock line="190">
          <description>Как использовать:
1) Можно передать просто массив строк полей, и по всем полям будет сортировка ASC
2) Можно передать массив массивов:
 например
   [
     'id'=&gt;'ASC',
     'name'=&gt;'DESC',
   ]</description>
          <long-description></long-description>
          <tag name="param" line="190" description="" type="array" variable="$fields">
            <type>array</type>
          </tag>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$fields</name>
          <default>null</default>
          <type>array</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="private" namespace="" line="211" package="Default">
        <name>hasOrderField</name>
        <full_name>\MongoDbCriteria::hasOrderField()</full_name>
        <docblock line="211">
          <description></description>
          <long-description></long-description>
          <tag name="param" line="211" description="" type="string" variable="$field">
            <type>string</type>
          </tag>
          <tag name="return" line="211" description="" type="boolean">
            <type>boolean</type>
          </tag>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$field</name>
          <default></default>
          <type>string</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="222" package="Default">
        <name>orderBy</name>
        <full_name>\MongoDbCriteria::orderBy()</full_name>
        <docblock line="222">
          <description></description>
          <long-description></long-description>
          <tag name="param" line="222" description="" type="string" variable="$field">
            <type>string</type>
          </tag>
          <tag name="param" line="222" description="" type="string" variable="$arrow">
            <type>string</type>
          </tag>
          <tag name="param" line="222" description="" type="boolean" variable="$multisort">
            <type>boolean</type>
          </tag>
          <tag name="return" line="222" description="" type="\MongoDbCriteria">
            <type>\MongoDbCriteria</type>
          </tag>
          <tag name="fluent" description="This method is part of a fluent interface and will return the same instance"/>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$field</name>
          <default></default>
          <type>string</type>
        </argument>
        <argument line="0" by_reference="false">
          <name>$arrow</name>
          <default>'ASC'</default>
          <type>string</type>
        </argument>
        <argument line="0" by_reference="false">
          <name>$multisort</name>
          <default>true</default>
          <type>boolean</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="private" namespace="" line="241" package="Default">
        <name>replaceOperator</name>
        <full_name>\MongoDbCriteria::replaceOperator()</full_name>
        <docblock line="241">
          <description></description>
          <long-description></long-description>
          <tag name="param" line="241" description="" type="string" variable="$operator">
            <type>string</type>
          </tag>
          <tag name="return" line="241" description="" type="string">
            <type>string</type>
          </tag>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$operator</name>
          <default></default>
          <type>string</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="254" package="Default">
        <name>setLimit</name>
        <full_name>\MongoDbCriteria::setLimit()</full_name>
        <docblock line="254">
          <description></description>
          <long-description></long-description>
          <tag name="param" line="254" description="" type="integer" variable="$limit">
            <type>integer</type>
          </tag>
          <tag name="return" line="254" description="" type="\MongoDbCriteria">
            <type>\MongoDbCriteria</type>
          </tag>
          <tag name="fluent" description="This method is part of a fluent interface and will return the same instance"/>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$limit</name>
          <default>-1</default>
          <type>integer</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="264" package="Default">
        <name>setOffset</name>
        <full_name>\MongoDbCriteria::setOffset()</full_name>
        <docblock line="264">
          <description></description>
          <long-description></long-description>
          <tag name="param" line="264" description="" type="integer" variable="$offset">
            <type>integer</type>
          </tag>
          <tag name="return" line="264" description="" type="\MongoDbCriteria">
            <type>\MongoDbCriteria</type>
          </tag>
          <tag name="fluent" description="This method is part of a fluent interface and will return the same instance"/>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$offset</name>
          <default>-1</default>
          <type>integer</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="275" package="Default">
        <name>compare</name>
        <full_name>\MongoDbCriteria::compare()</full_name>
        <docblock line="275">
          <description></description>
          <long-description></long-description>
          <tag name="param" line="275" description="" type="string" variable="$field">
            <type>string</type>
          </tag>
          <tag name="param" line="275" description="" type="mixed" variable="$value">
            <type>mixed</type>
          </tag>
          <tag name="param" line="275" description="" type="string" variable="$booleanOperator">
            <type>string</type>
          </tag>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$field</name>
          <default></default>
          <type>string</type>
        </argument>
        <argument line="0" by_reference="false">
          <name>$value</name>
          <default></default>
          <type>mixed</type>
        </argument>
        <argument line="0" by_reference="false">
          <name>$booleanOperator</name>
          <default>'AND'</default>
          <type>string</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="291" package="Default">
        <name>addCondition</name>
        <full_name>\MongoDbCriteria::addCondition()</full_name>
        <docblock line="291">
          <description></description>
          <long-description></long-description>
          <tag name="param" line="291" description="" type="string" variable="$field">
            <type>string</type>
          </tag>
          <tag name="param" line="291" description="" type="string" variable="$compareOperator">
            <type>string</type>
          </tag>
          <tag name="param" line="291" description="" type="mixed" variable="$value">
            <type>mixed</type>
          </tag>
          <tag name="param" line="291" description="" type="string" variable="$booleanOperator">
            <type>string</type>
          </tag>
          <tag name="return" line="291" description="" type="\MongoDbCriteria">
            <type>\MongoDbCriteria</type>
          </tag>
          <tag name="fluent" description="This method is part of a fluent interface and will return the same instance"/>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$field</name>
          <default></default>
          <type>string</type>
        </argument>
        <argument line="0" by_reference="false">
          <name>$compareOperator</name>
          <default></default>
          <type>string</type>
        </argument>
        <argument line="0" by_reference="false">
          <name>$value</name>
          <default></default>
          <type>mixed</type>
        </argument>
        <argument line="0" by_reference="false">
          <name>$booleanOperator</name>
          <default>'AND'</default>
          <type>string</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="325" package="Default">
        <name>addExistsCondition</name>
        <full_name>\MongoDbCriteria::addExistsCondition()</full_name>
        <docblock line="325">
          <description></description>
          <long-description></long-description>
          <tag name="param" line="325" description="" type="string" variable="$field">
            <type>string</type>
          </tag>
          <tag name="param" line="325" description="" type="string" variable="$booleanOperator">
            <type>string</type>
          </tag>
          <tag name="return" line="325" description="" type="\MongoDbCriteria">
            <type>\MongoDbCriteria</type>
          </tag>
          <tag name="fluent" description="This method is part of a fluent interface and will return the same instance"/>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$field</name>
          <default></default>
          <type>string</type>
        </argument>
        <argument line="0" by_reference="false">
          <name>$booleanOperator</name>
          <default>'AND'</default>
          <type>string</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="337" package="Default">
        <name>compareLike</name>
        <full_name>\MongoDbCriteria::compareLike()</full_name>
        <docblock line="337">
          <description></description>
          <long-description></long-description>
          <tag name="param" line="337" description="" type="string" variable="$field">
            <type>string</type>
          </tag>
          <tag name="param" line="337" description="" type="mixed" variable="$value">
            <type>mixed</type>
          </tag>
          <tag name="param" line="337" description="" type="string" variable="$booleanOperator">
            <type>string</type>
          </tag>
          <tag name="return" line="337" description="" type="\MongoDbCriteria">
            <type>\MongoDbCriteria</type>
          </tag>
          <tag name="fluent" description="This method is part of a fluent interface and will return the same instance"/>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$field</name>
          <default></default>
          <type>string</type>
        </argument>
        <argument line="0" by_reference="false">
          <name>$value</name>
          <default></default>
          <type>mixed</type>
        </argument>
        <argument line="0" by_reference="false">
          <name>$booleanOperator</name>
          <default>'AND'</default>
          <type>string</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="355" package="Default">
        <name>addLikeCondition</name>
        <full_name>\MongoDbCriteria::addLikeCondition()</full_name>
        <docblock line="355">
          <description></description>
          <long-description></long-description>
          <tag name="param" line="355" description="" type="string" variable="$field">
            <type>string</type>
          </tag>
          <tag name="param" line="355" description="" type="mixed" variable="$value">
            <type>mixed</type>
          </tag>
          <tag name="param" line="355" description="" type="string" variable="$booleanOperator">
            <type>string</type>
          </tag>
          <tag name="return" line="355" description="" type="\MongoDbCriteria">
            <type>\MongoDbCriteria</type>
          </tag>
          <tag name="fluent" description="This method is part of a fluent interface and will return the same instance"/>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$field</name>
          <default></default>
          <type>string</type>
        </argument>
        <argument line="0" by_reference="false">
          <name>$value</name>
          <default></default>
          <type>mixed</type>
        </argument>
        <argument line="0" by_reference="false">
          <name>$booleanOperator</name>
          <default>'AND'</default>
          <type>string</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="368" package="Default">
        <name>compareDate</name>
        <full_name>\MongoDbCriteria::compareDate()</full_name>
        <docblock line="368">
          <description></description>
          <long-description></long-description>
          <tag name="param" line="368" description="" type="string" variable="$field">
            <type>string</type>
          </tag>
          <tag name="param" line="368" description="" type="integer|string|\MongoDate" variable="$value">
            <type>integer</type>
            <type>string</type>
            <type>\MongoDate</type>
          </tag>
          <tag name="param" line="368" description="" type="string" variable="$booleanOperator">
            <type>string</type>
          </tag>
          <tag name="return" line="368" description="" type="\MongoDbCriteria">
            <type>\MongoDbCriteria</type>
          </tag>
          <tag name="fluent" description="This method is part of a fluent interface and will return the same instance"/>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$field</name>
          <default></default>
          <type>string</type>
        </argument>
        <argument line="0" by_reference="false">
          <name>$value</name>
          <default></default>
          <type>integer|string|\MongoDate</type>
        </argument>
        <argument line="0" by_reference="false">
          <name>$booleanOperator</name>
          <default>'AND'</default>
          <type>string</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="404" package="Default">
        <name>addRegexpCondition</name>
        <full_name>\MongoDbCriteria::addRegexpCondition()</full_name>
        <docblock line="404">
          <description></description>
          <long-description></long-description>
          <tag name="param" line="404" description="" type="string" variable="$field">
            <type>string</type>
          </tag>
          <tag name="param" line="404" description="" type="\MongoRegex" variable="$regex">
            <type>\MongoRegex</type>
          </tag>
          <tag name="param" line="404" description="" type="string" variable="$booleanOperator">
            <type>string</type>
          </tag>
          <tag name="return" line="404" description="" type="\MongoDbCriteria">
            <type>\MongoDbCriteria</type>
          </tag>
          <tag name="fluent" description="This method is part of a fluent interface and will return the same instance"/>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$field</name>
          <default></default>
          <type>string</type>
        </argument>
        <argument line="0" by_reference="false">
          <name>$regex</name>
          <default></default>
          <type>\MongoRegex</type>
        </argument>
        <argument line="0" by_reference="false">
          <name>$booleanOperator</name>
          <default>'AND'</default>
          <type>string</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="410" package="Default">
        <name>addSubDocumentCondition</name>
        <full_name>\MongoDbCriteria::addSubDocumentCondition()</full_name>
        <docblock line="410">
          <description></description>
          <long-description></long-description>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$field</name>
          <default></default>
          <type/>
        </argument>
        <argument line="0" by_reference="false">
          <name>$subField</name>
          <default></default>
          <type/>
        </argument>
        <argument line="0" by_reference="false">
          <name>$operator</name>
          <default></default>
          <type/>
        </argument>
        <argument line="0" by_reference="false">
          <name>$value</name>
          <default></default>
          <type/>
        </argument>
        <argument line="0" by_reference="false">
          <name>$booleanOperator</name>
          <default>'AND'</default>
          <type/>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="447" package="Default">
        <name>addRawCondition</name>
        <full_name>\MongoDbCriteria::addRawCondition()</full_name>
        <docblock line="447">
          <description></description>
          <long-description></long-description>
          <tag name="param" line="447" description="" type="string" variable="$field">
            <type>string</type>
          </tag>
          <tag name="param" line="447" description="" type="array" variable="$rawExpression">
            <type>array</type>
          </tag>
          <tag name="param" line="447" description="" type="string" variable="$booleanOperator">
            <type>string</type>
          </tag>
          <tag name="return" line="447" description="" type="\MongoDbCriteria">
            <type>\MongoDbCriteria</type>
          </tag>
          <tag name="fluent" description="This method is part of a fluent interface and will return the same instance"/>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$field</name>
          <default></default>
          <type>string</type>
        </argument>
        <argument line="0" by_reference="false">
          <name>$rawExpression</name>
          <default></default>
          <type>array</type>
        </argument>
        <argument line="0" by_reference="false">
          <name>$booleanOperator</name>
          <default>'AND'</default>
          <type>string</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="465" package="Default">
        <name>setCondition</name>
        <full_name>\MongoDbCriteria::setCondition()</full_name>
        <docblock line="465">
          <description>Add raw expression</description>
          <long-description></long-description>
          <tag name="param" line="465" description="" type="array" variable="$expression">
            <type>array</type>
          </tag>
          <tag name="return" line="465" description="" type="\MongoDbCriteria">
            <type>\MongoDbCriteria</type>
          </tag>
          <tag name="fluent" description="This method is part of a fluent interface and will return the same instance"/>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$expression</name>
          <default></default>
          <type>array</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="472" package="Default">
        <name>addNearCondition</name>
        <full_name>\MongoDbCriteria::addNearCondition()</full_name>
        <docblock line="472">
          <description></description>
          <long-description></long-description>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$field</name>
          <default></default>
          <type/>
        </argument>
        <argument line="0" by_reference="false">
          <name>$point</name>
          <default></default>
          <type>\GeoPoint</type>
        </argument>
        <argument line="0" by_reference="false">
          <name>$booleanOperator</name>
          <default>'AND'</default>
          <type/>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="545" package="Default">
        <name>addInCondition</name>
        <full_name>\MongoDbCriteria::addInCondition()</full_name>
        <docblock line="545">
          <description></description>
          <long-description></long-description>
          <tag name="param" line="545" description="" type="string" variable="$field">
            <type>string</type>
          </tag>
          <tag name="param" line="545" description="" type="array" variable="$values">
            <type>array</type>
          </tag>
          <tag name="param" line="545" description="" type="string" variable="$booleanOperator">
            <type>string</type>
          </tag>
          <tag name="return" line="545" description="" type="\MongoDbCriteria">
            <type>\MongoDbCriteria</type>
          </tag>
          <tag name="fluent" description="This method is part of a fluent interface and will return the same instance"/>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$field</name>
          <default></default>
          <type>string</type>
        </argument>
        <argument line="0" by_reference="false">
          <name>$values</name>
          <default></default>
          <type>array</type>
        </argument>
        <argument line="0" by_reference="false">
          <name>$booleanOperator</name>
          <default>'AND'</default>
          <type>string</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="569" package="Default">
        <name>addNotInCondition</name>
        <full_name>\MongoDbCriteria::addNotInCondition()</full_name>
        <docblock line="569">
          <description></description>
          <long-description></long-description>
          <tag name="param" line="569" description="" type="string" variable="$field">
            <type>string</type>
          </tag>
          <tag name="param" line="569" description="" type="array" variable="$values">
            <type>array</type>
          </tag>
          <tag name="param" line="569" description="" type="string" variable="$booleanOperator">
            <type>string</type>
          </tag>
          <tag name="return" line="569" description="" type="\MongoDbCriteria">
            <type>\MongoDbCriteria</type>
          </tag>
          <tag name="fluent" description="This method is part of a fluent interface and will return the same instance"/>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$field</name>
          <default></default>
          <type>string</type>
        </argument>
        <argument line="0" by_reference="false">
          <name>$values</name>
          <default></default>
          <type>array</type>
        </argument>
        <argument line="0" by_reference="false">
          <name>$booleanOperator</name>
          <default>'AND'</default>
          <type>string</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="590" package="Default">
        <name>mergeWith</name>
        <full_name>\MongoDbCriteria::mergeWith()</full_name>
        <docblock line="590">
          <description></description>
          <long-description></long-description>
          <tag name="param" line="590" description="" type="array|\MongoDbCriteria" variable="$criteria">
            <type>array</type>
            <type>\MongoDbCriteria</type>
          </tag>
          <tag name="return" line="590" description="" type="\MongoDbCriteria">
            <type>\MongoDbCriteria</type>
          </tag>
          <tag name="fluent" description="This method is part of a fluent interface and will return the same instance"/>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$criteria</name>
          <default></default>
          <type>array|\MongoDbCriteria</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="607" package="Default">
        <name>mergeWithBuilder</name>
        <full_name>\MongoDbCriteria::mergeWithBuilder()</full_name>
        <docblock line="607">
          <description></description>
          <long-description></long-description>
          <tag name="param" line="607" description="" type="\MongoDbCriteria" variable="$builder">
            <type>\MongoDbCriteria</type>
          </tag>
          <tag name="return" line="607" description="" type="\MongoDbCriteria">
            <type>\MongoDbCriteria</type>
          </tag>
          <tag name="fluent" description="This method is part of a fluent interface and will return the same instance"/>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$builder</name>
          <default></default>
          <type>\MongoDbCriteria</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="626" package="Default">
        <name>getQuery</name>
        <full_name>\MongoDbCriteria::getQuery()</full_name>
        <docblock line="626">
          <description></description>
          <long-description></long-description>
          <tag name="return" line="626" description="" type="array&lt;mixed,\string&gt;">
            <type>array&lt;mixed,\string&gt;</type>
          </tag>
        </docblock>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="634" package="Default">
        <name>buildCursor</name>
        <full_name>\MongoDbCriteria::buildCursor()</full_name>
        <docblock line="634">
          <description></description>
          <long-description></long-description>
          <tag name="return" line="634" description="" type="\MongoCursor">
            <type>\MongoCursor</type>
          </tag>
        </docblock>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="649" package="Default">
        <name>getSelect</name>
        <full_name>\MongoDbCriteria::getSelect()</full_name>
        <docblock line="649">
          <description></description>
          <long-description></long-description>
          <tag name="return" line="649" description="" type="array&lt;mixed,string&gt;">
            <type>array&lt;mixed,string&gt;</type>
          </tag>
        </docblock>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="654" package="Default">
        <name>configureCursor</name>
        <full_name>\MongoDbCriteria::configureCursor()</full_name>
        <docblock line="654">
          <description></description>
          <long-description></long-description>
        </docblock>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="667" package="Default">
        <name>getOffset</name>
        <full_name>\MongoDbCriteria::getOffset()</full_name>
        <docblock line="667">
          <description></description>
          <long-description></long-description>
          <tag name="return" line="667" description="" type="integer">
            <type>integer</type>
          </tag>
        </docblock>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="675" package="Default">
        <name>getLimit</name>
        <full_name>\MongoDbCriteria::getLimit()</full_name>
        <docblock line="675">
          <description></description>
          <long-description></long-description>
          <tag name="return" line="675" description="" type="integer">
            <type>integer</type>
          </tag>
        </docblock>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="683" package="Default">
        <name>getOrder</name>
        <full_name>\MongoDbCriteria::getOrder()</full_name>
        <docblock line="683">
          <description></description>
          <long-description></long-description>
          <tag name="return" line="683" description="" type="array&lt;mixed,string&gt;|null">
            <type>array&lt;mixed,string&gt;</type>
            <type>null</type>
          </tag>
        </docblock>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="688" package="Default">
        <name>validate</name>
        <full_name>\MongoDbCriteria::validate()</full_name>
        <docblock line="688">
          <description></description>
          <long-description></long-description>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$model</name>
          <default></default>
          <type>\MongoRecord</type>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="715" package="Default">
        <name>removeCondition</name>
        <full_name>\MongoDbCriteria::removeCondition()</full_name>
        <docblock line="715">
          <description></description>
          <long-description></long-description>
          <tag name="param" line="715" description="" type="" variable="$field"/>
        </docblock>
        <argument line="0" by_reference="false">
          <name>$field</name>
          <default></default>
          <type/>
        </argument>
      </method>
      <method final="false" abstract="false" static="false" visibility="public" namespace="" line="732" package="Default">
        <name>__debugInfo</name>
        <full_name>\MongoDbCriteria::__debugInfo()</full_name>
        <docblock line="732">
          <description></description>
          <long-description></long-description>
          <tag name="return" line="732" description="" type="array&lt;mixed,\string&gt;">
            <type>array&lt;mixed,\string&gt;</type>
          </tag>
        </docblock>
      </method>
      <property final="false" static="false" visibility="public" line="10">
        <name>$limit</name>
        <default/>
        <docblock>
          <description/>
          <long-description/>
          <tag name="var" description="" type="integer" line="10">
            <type by_reference="false">integer</type>
          </tag>
          <tag name="magic" line="10"/>
          <tag name="property" line="10" description="" type="integer" variable="$limit">
            <type>integer</type>
          </tag>
        </docblock>
      </property>
      <property final="false" static="false" visibility="public" line="10">
        <name>$offset</name>
        <default/>
        <docblock>
          <description/>
          <long-description/>
          <tag name="var" description="" type="integer" line="10">
            <type by_reference="false">integer</type>
          </tag>
          <tag name="magic" line="10"/>
          <tag name="property" line="10" description="" type="integer" variable="$offset">
            <type>integer</type>
          </tag>
        </docblock>
      </property>
    </class>
    <parse_markers>
      <error line="0" code="PPC:ERR-50000">No summary was found for this file</error>
      <error line="89" code="PPC:ERR-50008">No summary for method mergeWithArray()</error>
      <error line="97" code="PPC:ERR-50008">No summary for method checkTopLevelOperators()</error>
      <error line="127" code="PPC:ERR-50008">No summary for method getConditions()</error>
      <error line="139" code="PPC:ERR-50008">No summary for method setCollection()</error>
      <error line="147" code="PPC:ERR-50008">No summary for method setCursor()</error>
      <error line="211" code="PPC:ERR-50008">No summary for method hasOrderField()</error>
      <error line="222" code="PPC:ERR-50008">No summary for method orderBy()</error>
      <error line="241" code="PPC:ERR-50008">No summary for method replaceOperator()</error>
      <error line="254" code="PPC:ERR-50008">No summary for method setLimit()</error>
      <error line="264" code="PPC:ERR-50008">No summary for method setOffset()</error>
      <error line="275" code="PPC:ERR-50008">No summary for method compare()</error>
      <error line="291" code="PPC:ERR-50008">No summary for method addCondition()</error>
      <error line="325" code="PPC:ERR-50008">No summary for method addExistsCondition()</error>
      <error line="337" code="PPC:ERR-50008">No summary for method compareLike()</error>
      <error line="355" code="PPC:ERR-50008">No summary for method addLikeCondition()</error>
      <error line="368" code="PPC:ERR-50008">No summary for method compareDate()</error>
      <error line="404" code="PPC:ERR-50008">No summary for method addRegexpCondition()</error>
      <error line="410" code="PPC:ERR-50015">Argument $field is missing from the Docblock of addSubDocumentCondition</error>
      <error line="410" code="PPC:ERR-50015">Argument $subField is missing from the Docblock of addSubDocumentCondition</error>
      <error line="410" code="PPC:ERR-50015">Argument $operator is missing from the Docblock of addSubDocumentCondition</error>
      <error line="410" code="PPC:ERR-50015">Argument $value is missing from the Docblock of addSubDocumentCondition</error>
      <error line="410" code="PPC:ERR-50015">Argument $booleanOperator is missing from the Docblock of addSubDocumentCondition</error>
      <error line="410" code="PPC:ERR-50008">No summary for method addSubDocumentCondition()</error>
      <error line="447" code="PPC:ERR-50008">No summary for method addRawCondition()</error>
      <error line="472" code="PPC:ERR-50015">Argument $field is missing from the Docblock of addNearCondition</error>
      <error line="472" code="PPC:ERR-50015">Argument $point is missing from the Docblock of addNearCondition</error>
      <error line="472" code="PPC:ERR-50015">Argument $booleanOperator is missing from the Docblock of addNearCondition</error>
      <error line="472" code="PPC:ERR-50008">No summary for method addNearCondition()</error>
      <error line="545" code="PPC:ERR-50008">No summary for method addInCondition()</error>
      <error line="569" code="PPC:ERR-50008">No summary for method addNotInCondition()</error>
      <error line="590" code="PPC:ERR-50008">No summary for method mergeWith()</error>
      <error line="607" code="PPC:ERR-50008">No summary for method mergeWithBuilder()</error>
      <error line="626" code="PPC:ERR-50008">No summary for method getQuery()</error>
      <error line="634" code="PPC:ERR-50008">No summary for method buildCursor()</error>
      <error line="649" code="PPC:ERR-50008">No summary for method getSelect()</error>
      <error line="654" code="PPC:ERR-50008">No summary for method configureCursor()</error>
      <error line="667" code="PPC:ERR-50008">No summary for method getOffset()</error>
      <error line="675" code="PPC:ERR-50008">No summary for method getLimit()</error>
      <error line="683" code="PPC:ERR-50008">No summary for method getOrder()</error>
      <error line="688" code="PPC:ERR-50015">Argument $model is missing from the Docblock of validate</error>
      <error line="688" code="PPC:ERR-50008">No summary for method validate()</error>
      <error line="715" code="PPC:ERR-50008">No summary for method removeCondition()</error>
      <error line="732" code="PPC:ERR-50008">No summary for method __debugInfo()</error>
      <error line="42" code="PPC:ERR-50007">No summary for property $mongoOps</error>
      <error line="57" code="PPC:ERR-50007">No summary for property $query</error>
      <error line="69" code="PPC:ERR-50007">No summary for property $cursor</error>
      <error line="74" code="PPC:ERR-50007">No summary for property $collection</error>
    </parse_markers>
    <source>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</source>
  </file>
  <package name="Default" full_name="Default"/>
  <package name="global" full_name="global"/>
  <namespace name="global" full_name="global"/>
  <deprecated count="1"/>
</project>
