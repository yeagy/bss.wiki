#### Enchanced JDBC Support
BSS provides utilities to ease the JDBC you still have to do manually, featuring a compact lambda based API:
``` java
BetterSqlSupport sqlSupport = BetterSqlSupport.fromDefaults();

String insert = "INSERT INTO test_bean (some_long, some_string, some_dtm) VALUES (:some_long, :some_string, :some_dtm)";
Long key = sqlSupport.insert(connection, insert, ps -> {
    ps.setLong("some_long", Long.MAX_VALUE);
    ps.setString("some_string", "test string");
    ps.setTimestamp("some_dtm", Instant.now());
});
assertThat(key, not(equalTo(0)));

String select = "SELECT * FROM test_bean WHERE test_key = :test_key";
TestBean bean = sqlSupport.query(connection, select, ps -> ps.setLong("test_key", key),
                rs -> new TestBean(rs.getLong("test_key"), rs.getLong("some_long"), rs.getString("some_string"), rs.getTimestamp("some_dtm")));
assertThat(bean.getSomeString(), equalTo("test string"));

String update = "UPDATE test_bean SET some_long = :some_long, some_string = :some_string, some_dtm = :some_dtm WHERE test_key = :test_key";
int rowsUpdated = sqlSupport.update(connection, update, ps -> {
    ps.setLong("some_long", bean.getSomeLong());
    ps.setString("some_string", "changed string");
    ps.setTimestamp("some_dtm", bean.getSomeDtm());
    ps.setLong("test_key", key);
});
assertThat(rowsUpdated, equalTo(1));

String delete = "DELETE FROM test_bean WHERE test_key = :test_key";
int rowsDeleted = sqlSupport.update(connection, delete, ps -> ps.setLong("test_key", key));
assertThat(rowsDeleted, equalTo(1));
```

Additional cascading builder API for added flexibility.
```java
String insert = "INSERT INTO test_bean (some_long, some_string, some_dtm) VALUES (:some_long, :some_string, :some_dtm)";
Long key = sqlSupport.builder(insert)
    .statementBinding(ps -> {
        ps.setLong("some_long", Long.MAX_VALUE);
        ps.setString("some_string", "test string");
        ps.setTimestamp("some_dtm", Instant.now());
    }).executeInsert(connection);
assertThat(key, not(equalTo(0)));

String select = "SELECT * FROM test_bean WHERE test_key = :test_key";
TestBean bean = sqlSupport.builder(select)
    .statementBinding(ps -> ps.setLong("test_key", key))
    .resultMapping(rs -> new TestBean(rs.getLong("test_key"), rs.getLong("some_long"), rs.getString("some_string"), rs.getTimestamp("some_dtm")))
    .executeQuery(connection);
assertNotNull(bean);
```
Example table (postgres syntax):
``` sql
CREATE TABLE test_bean (
  test_key    BIGSERIAL PRIMARY KEY,
  some_long   BIGINT    NOT NULL,
  some_string VARCHAR,
  some_dtm    TIMESTAMP
);
```