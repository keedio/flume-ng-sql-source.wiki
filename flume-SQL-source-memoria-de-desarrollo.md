### # Estado del plugin flume-ng-sql:



* 	pendiente de pruebas unitarias y estress

* 	pendiente de probar con base de datos sql server. (ok)

* 	Pendiente de probar con base de datos oracle.

* 	Pendiente de probar con base de datos db2

* 	subido a github y fork al proyecto original de Marcelo.
* Modificado para drivers además de mysql


### # notas para configuración del agente para sqlserver:

el componente "nombre de tabla" un agente cuya fuente es una bbdd sqlserver debe ser especificado como la cadena NOMBREBASESDATOS.dbo.NOMBRETABLA
ejemplo: agent.sources.sqlserver1.table = TESTDB.dbo.testTable

Pruebas de carga en servidor sqlserver realizadas.

### # notas para configuración del agente para oracle:
nota: más específicamente las pruebas se ha hecho sobre oracle express 11g
cadena de conexión para el agente:
jdbc:oracle:thin:@servername:1521/databaseDB
pruebas ok sobre bbdd oracle en windows 2008 r2


