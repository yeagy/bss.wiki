#####:named parameters!!
BPS still supports standard positional ? parameters as well. In fact, BPS can handle a mixture of both styles!
```java
String select = "SELECT * FROM test_bean WHERE test_key = :key";
try(BetterPreparedStatement bps = BetterPreparedStatement.create(connection, select)){
    bps.setLong("key", 123L);
    ...
}
```
#####null-safe primitive set methods!
```java
//JDBC
if(foo != null){
    ps.setLong(1, foo);
} else {
    ps.setNull(1, Types.BIGINT);
}

//BPS
bps.setLongNullable("foo", foo);
```
#####java 8 time set methods
```java
bps.setTime("clock", LocalTime.now());
bps.setDate("today", LocalDate.now());
bps.setTimestamp("now", LocalDateTime.now());
```
#####automagic create/set array methods!
Uses common sense to pick the appropriate SQL type for the object type used. Currently works on Postgres.
```java
List<Long> keys = Arrays.asList(1L, 2L, 3L);
///JDBC
Array array = connection.createArrayOf("bigint", keys.toArray());
ps.setArray(1, array);

//BPS
bps.setArray("keys", keys);
```
#####IN clause support with array simulation!!!
Database drivers like Postgres can use JDBC arrays to easily marry the PreparedStatement and the IN clause. But for database drivers like MySQL which don't support JDBC arrays, you are forced to expand the parameter tokens with the number of elements present, and then set them all individually. BPS can do this all for you by hijacking the setArray methods.
```java
List<Long> keys = Arrays.asList(1L, 2L, 3L);
String select = "SELECT * FROM test_bean WHERE test_key IN (:keys)";
try(BetterPreparedStatement bps = BetterPreparedStatement.create(connection, select, false, true)){
    bps.setArray("test_key", keys);//not really using a JDBC array behind the scenes
    ...
}
```