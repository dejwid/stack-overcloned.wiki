```sql
MariaDB [stackovercloned]> describe posts;
+------------+--------------+------+-----+---------------------+----------------+
| Field      | Type         | Null | Key | Default             | Extra          |
+------------+--------------+------+-----+---------------------+----------------+
| id         | int(11)      | NO   | PRI | NULL                | auto_increment |
| title      | text         | YES  |     | NULL                |                |
| content    | text         | YES  |     | NULL                |                |
| parent_id  | int(11)      | YES  |     | NULL                |                |
| author_id  | int(11)      | YES  |     | NULL                |                |
| type       | varchar(100) | YES  |     | NULL                |                |
| created_at | datetime     | YES  |     | current_timestamp() |                |
+------------+--------------+------+-----+---------------------+----------------+
7 rows in set (0.005 sec)

MariaDB [stackovercloned]> describe question_tags;
+-------------+---------+------+-----+---------+-------+
| Field       | Type    | Null | Key | Default | Extra |
+-------------+---------+------+-----+---------+-------+
| question_id | int(11) | YES  |     | NULL    |       |
| tag_id      | int(11) | YES  |     | NULL    |       |
+-------------+---------+------+-----+---------+-------+
2 rows in set (0.004 sec)

MariaDB [stackovercloned]> describe tags;
+-------+--------------+------+-----+---------+----------------+
| Field | Type         | Null | Key | Default | Extra          |
+-------+--------------+------+-----+---------+----------------+
| id    | int(11)      | NO   | PRI | NULL    | auto_increment |
| name  | varchar(255) | YES  |     | NULL    |                |
+-------+--------------+------+-----+---------+----------------+
2 rows in set (0.005 sec)

MariaDB [stackovercloned]> describe user_tags;
+---------+---------+------+-----+---------+-------+
| Field   | Type    | Null | Key | Default | Extra |
+---------+---------+------+-----+---------+-------+
| user_id | int(11) | YES  |     | NULL    |       |
| tag_id  | int(11) | YES  |     | NULL    |       |
+---------+---------+------+-----+---------+-------+
2 rows in set (0.004 sec)

MariaDB [stackovercloned]> describe users;
+----------+--------------+------+-----+---------+----------------+
| Field    | Type         | Null | Key | Default | Extra          |
+----------+--------------+------+-----+---------+----------------+
| id       | int(11)      | NO   | PRI | NULL    | auto_increment |
| email    | varchar(255) | NO   |     | NULL    |                |
| password | varchar(255) | YES  |     | NULL    |                |
| token    | varchar(255) | YES  |     | NULL    |                |
| name     | varchar(255) | YES  |     | NULL    |                |
+----------+--------------+------+-----+---------+----------------+
5 rows in set (0.004 sec)

MariaDB [stackovercloned]> describe votes;
+---------+---------+------+-----+---------+----------------+
| Field   | Type    | Null | Key | Default | Extra          |
+---------+---------+------+-----+---------+----------------+
| id      | int(11) | NO   | PRI | NULL    | auto_increment |
| post_id | int(11) | YES  |     | NULL    |                |
| user_id | int(11) | YES  |     | NULL    |                |
| vote    | int(11) | YES  |     | NULL    |                |
+---------+---------+------+-----+---------+----------------+
4 rows in set (0.004 sec)
```