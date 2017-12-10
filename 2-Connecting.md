# [MySQLm::__construct & MySQLm::connect & MySQLm::connect_ndb]

New Format for **1.5.0**:

`$msql = new MySQLm('host', 'port', 'user', 'pass', 'charset');`

MySQL Default Port: 3306

MySQL Default Charset: utf-8 (Leave blank for utf8 autoselect)

Excemple:

* `$msql = new MySQLm('lcoalhost', 3306, 'localuser', 'localpass', 'utf8');`
* `$msql = new MySQLm('lcoalhost', 3306, 'localuser', 'localpass', '');`

![This image should be loaded here -> http://dl.atvg-studios.at/_github_wiki/_mysqlm/connecting.png](http://dl.atvg-studios.at/_github_wiki/_mysqlm/connecting.png)