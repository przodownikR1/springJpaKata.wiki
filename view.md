mysql>  CREATE TABLE t (qty INT, price INT);
Query OK, 0 rows affected (0,00 sec)

mysql> INSERT INTO t VALUES(3, 50);
Query OK, 1 row affected (0,00 sec)

mysql> select * from t;
+------+-------+
| qty  | price |
+------+-------+
|    3 |    50 |
+------+-------+
1 row in set (0,00 sec)

mysql> CREATE VIEW v AS SELECT qty, price, qty*price AS value FROM t;
Query OK, 0 rows affected (0,00 sec)

mysql> select * from v;
+------+-------+-------+
| qty  | price | value |
+------+-------+-------+
|    3 |    50 |   150 |
+------+-------+-------+
1 row in set (0,00 sec)

mysql> update v set price = 30 where qty = 3;
Query OK, 1 row affected (0,01 sec)
Rows matched: 1  Changed: 1  Warnings: 0

mysql> select * from v;
+------+-------+-------+
| qty  | price | value |
+------+-------+-------+
|    3 |    30 |    90 |
+------+-------+-------+
1 row in set (0,00 sec)

mysql> select * from t;
+------+-------+
| qty  | price |
+------+-------+
|    3 |    30 |
+------+-------+
1 row in set (0,00 sec)
