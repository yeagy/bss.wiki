#####null-safe primitive get methods!
```java
//JDBC
Long key = rs.getLong("key");//null column returns 0
if(rs.wasNull()){
    key = null;
}

//BRS
Long key = brs.getLongNullable("key");
```
#####java 8 time get methods
```java
LocalTime clock = brs.getLocalTime("clock");
LocalDate day = brs.getLocalDate("day");
LocalDateTime dtm = brs.getLocalDateTime("dtm");
```
#####SQL arrays casted to their java type
```java
//JDBC
Array array = rs.getArray("keys");
Long[] keys = (Long[]) array.getArray();

//BRS
Long[] keys = brs.getArrayCasted("keys");
```