
## Hive修改表名，列名，列注释，表注释，增加列，调整列顺序，属性名等操作

Alter Table是在Hive中用来修改的表。
语法
声明接受任意属性，我们希望在一个表中修改以下语法。
<pre>
ALTER TABLE name RENAME TO new_name
ALTER TABLE name ADD COLUMNS (col_spec[, col_spec ...])
ALTER TABLE name DROP [COLUMN] column_name
ALTER TABLE name CHANGE column_name new_name new_type
ALTER TABLE name REPLACE COLUMNS (col_spec[, col_spec ...])
</pre>

#### （1）、重命名表

Rename To… 语句

<pre> ALTER TABLE table_name RENAME TO new_table_name;</pre>

上面这个命令可以重命名表，数据所在的位置改变，但分区名都没有改变。

下面是查询重命名表，把 employee 修改为 emp。
<pre>ALTER TABLE employee RENAME TO emp;</pre>

#### （2）、改变列名/类型/位置/注释
<pre>
ALTER TABLE table_name CHANGE
[CLOUMN] col_old_name col_new_name column_type
[CONMMENT col_conmment]
[FIRST|AFTER column_name];
</pre>

这个命令可以修改表的列名，数据类型，列注释和列所在的位置顺序，FIRST将列放在第一列，AFTER col_name将列放在col_name后面一列，

例子1：

<pre>ALTER TABLE test_table CHANGE col1 col2 STRING COMMENT 'The datatype of col2 is STRING' AFTER col3;</pre>

上面的语句将列名col2修改为col2，数据类型为STRING并添加注释，最后将这一列放在col3后面。

例子2：下表包含employee表的字段，它显示的字段要被更改（粗体）。
<pre>
字段名	从数据类型转换	更改字段名称	转换为数据类型
eid	int	eid	int
name	String	ename	String
salary	Float	salary	Double
designation	String	designation	String
</pre>
下面查询重命名使用上述数据的列名和列数据类型：
<pre>
hive> ALTER TABLE employee CHANGE name ename String;
hive> ALTER TABLE employee CHANGE salary salary Double;
</pre>

#### （3）、增加/更新列

ADD COLUMNS允许用户在当前列的末尾，分区列之前添加新的列，REPLACE COLUMNS允许用户更新列，更新的过程是先删除当前的列，然后在加入新的列。注：只有在使用native的SerDE时才可以这么做。
<pre>
ALTER TABLE table_name ADD|REPLACE COLUMNS (col_name data_type [CONMMENT col_comment], ...);
</pre>
添加列语句，下面的查询增加了一个列名dept在employee表。
<pre>
hive> ALTER TABLE employee ADD COLUMNS (dept STRING COMMENT 'Department name');
</pre>
REPLACE语句

以下从employee表中查询删除的所有列，并使用emp替换列：
<pre>
hive> ALTER TABLE employee REPLACE COLUMNS ( eid INT empid Int, ename STRING name String);
</pre>
#### （4）、增加表的属性
<pre>
ALTER TABLE table_name SET TBLPEOPERTIES table_properties;
</pre>
用户可以使用这个语句增加表属性,table_properties的结构为(property_name=property_value,property_name=property_value, ...)，目前last_modified_time(最后修改时间)，last_modified_user(做最后修改的用户)是由Hive自动管理的。用户可以向列中添加自己的属性，然后使用DISCRIBE EXTEBDED TABLE来获取这些信息。

#### （5）、增加SerDE属性
<pre>
ALTER TABLE table_name SET SERDE serde_class_name
[WHIT SERDEPROPERTIES serde_properties];
ALTER TABLE table_name SET SERDEPROPERTIES serde_properties;
</pre>
上面两个命令都允许用户想SerDE对象增加用户定义的元数据。Hive为了序列化和反序列化数据，将会初始化SerDE属性，并将属性传给表的SerDE。这样用户可以为自定义的SerDe存储属性。上面serde_properties的结构为(property_name=property_value,property_name=property_value, ...)。

#### （6）、修改表文件格式和组织
<pre>
ALTER TABLE table_name SET FILEFORMAT file_format;
ALTER TABLE table_name CLUSTERED BY (col_name, col_name, ...)
[SORTED By (col_name, ...)] INTO num_buckets BUCKETS;
</pre>
上面两个命令都修改了表的物理属性。

## hive 添加，修改，删除字段注意事项
<pre>
alter table table_name add  columns(location_id string) ；

alter table table_name change column complete_status complete_status string；
</pre>

# 修改字段名
alter table table_name add  columns(location_id string) ；

alter table table_name change column complete_status complete_status string；

使用alter table语句更新变结构时，由于默认更行现有表结构，对历史分区表元数据无改动，导致原有分区变数据，新字段为null，

![](https://img-blog.csdnimg.cn/20190123164205548.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L2dpdGh1Yl9senQ=,size_16,color_FFFFFF,t_70)

重新更新历史分区表也无动于衷，没有效果。

hive 1.1.0以前办法，

alter table table_name  partition(p='20190101') add  columns(location_id string) ；

alter table table_name partition(p='20190101') change column complete_status complete_status string；

通过添加partition一个一个分区修改 ，

hive 1.1.0后可以使用cascoda，在alter table语句后添加cascoda关键字执行，一劳永逸。

注意：CASCADE命令更改表更改列将更改表元数据的列，并将相同的更改级联到所有分区元数据

alter table table_name add  columns(location_id string) cascoda|restrict；

alter table table_name change column complete_status complete_status string cascoda|restrict；

官方解释：

The CASCADE|RESTRICT clause is available in Hive 1.1.0. ALTER TABLE CHANGE COLUMN with CASCADE command changes the columns of a table’s metadata, and cascades the same change to all the partition metadata. RESTRICT is the default, limiting column change only to table metadata.

ALTER TABLE CHANGE COLUMN CASCADE clause will override the table partition’s column metadata regardless of the table or partition’s protection mode. Use with discretion.

The column change command will only modify Hive’s metadata, and will not modify data. Users should make sure the actual data layout of the table/partition conforms with the metadata definition.
