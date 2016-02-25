#####:named parameters!!
```java
String select = "SELECT * FROM test_bean WHERE test_key = :test_key";
try(BetterPreparedStatement bps = BetterPreparedStatement.create(connection, select)){
    bps.setLong("test_key", 123L);
    ...
}
```
#####null-safe primitive set methods!
```java
//JDBC
if(foo != null){
    ps.setLong("foo", foo);
} else {
    ps.setNull("foo", Types.BIGINT);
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
#####IN clause support with array simulation!!! (for DBs that don't support arrays)
```java
List<Long> keys = Arrays.asList(1L, 2L, 3L);
String select = "SELECT * FROM test_bean WHERE test_key IN (:keys)";
try(BetterPreparedStatement bps = BetterPreparedStatement.create(connection, select, false, true)){
    bps.setArray("test_key", keys);//not really an array behind the scenes
    ...
}
```