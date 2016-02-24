#### Enchanced JDBC Support
BSS provides utilities to ease the JDBC you still have to do manually, featuring a simple lambda based API as well as a cascading builder for one-line JDBC calls.

Example of mixed method and builder styles:
``` java
BetterSqlSupport sqlSupport = BetterSqlSupport.fromDefaults();
Timestamp now = Timestamp.from(Instant.now());

String insert = "INSERT INTO test_bean (some_long, some_string, some_dtm) VALUES (:some_long, :some_string, :some_dtm)";
Long key = sqlSupport.insert(connection, insert, ps -> {
    ps.setLong("some_long", Long.MAX_VALUE);
    ps.setString("some_string", "test string");
    ps.setTimestamp("some_dtm", now);
});
assertThat(key, not(equalTo(0)));

String select = "SELECT * FROM test_bean WHERE test_key = :test_key";
TestBean bean = sqlSupport.builder(select)
        .statementBinding(ps -> ps.setLong("test_key", key))
        .resultMapping(rs -> new TestBean(rs.getLong("test_key"), rs.getLong("some_long"), rs.getString("some_string"), rs.getTimestamp("some_dtm")))
        .executeQuery(connection);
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
int rowsDeleted = sqlSupport.builder(delete)
        .statementBinding(ps -> ps.setLong("test_key", key))
        .executeUpdate(connection);
assertThat(rowsDeleted, equalTo(1));
```
