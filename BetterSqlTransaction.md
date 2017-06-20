Provides lambda friendly transactions.
``` java
BetterSqlMapper sqlMapper = BetterSqlMapper.fromDefaults();

TestBean testBean = BetterSqlTransaction.returning(conn -> {
    TestBean insert = sqlMapper.insert(conn, new TestBean(null, Long.MAX_VALUE, "test string", Timestamp.from(Instant.now())));
    sqlMapper.update(conn, new TestBean(insert.getTestKey(), insert.getSomeLong(), "changed string", insert.getSomeDtm()));
    return sqlMapper.find(conn, insert.getTestKey(), TestBean.class);
}).execute(connection);
assertNotNull(testBean);
assertThat(testBean.getSomeString(), equalTo("changed string"));
```