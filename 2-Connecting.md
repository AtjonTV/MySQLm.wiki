# [MySQLm::__construct & MySQLm::connect & MySQLm::connect_ndb]

**__construct** New Format for **1.5.0**:

`$msql = new MySQLm('host', 'port', 'user', 'pass', 'database', 'charset');`

MySQL Default Port: 3306

MySQL Default Charset: utf-8 (Leave blank for utf8 autoselect)

Excemple:

* `$msql = new MySQLm('lcoalhost', 3306, 'localuser', 'localpass', 'database', 'utf8');`
* `$msql = new MySQLm('lcoalhost', 3306, 'localuser', 'localpass', 'database', '');`

***

**connect** New Format for **1.5.0**:

`$msql->connect('host', 'port', 'user', 'pass', 'database', 'charset');`

Excemple:

* `$msql = new MySQLm('','','','','','');`
* `$msql->connect('lcoalhost', 3306, 'localuser', 'localpass', 'database', 'utf8');`
* `$msql->connect('lcoalhost', 3306, 'localuser', 'localpass', 'database', '');`

***

**connect_ndb** New Format for **1.5.0**:

`$msql->connect_ndb('host', 'port', 'user', 'pass', 'charset');`

Excemple:

* `$msql = new MySQLm('','','','','','');`
* `$msql->connect_ndb('lcoalhost', 3306, 'localuser', 'localpass', 'utf8');`
* `$msql->connect_ndb('lcoalhost', 3306, 'localuser', 'localpass', '');`

![This image should be loaded here -> http://dl.atvg-studios.at/_github_wiki/_mysqlm/connecting.png](http://dl.atvg-studios.at/_github_wiki/_mysqlm/connecting.png)