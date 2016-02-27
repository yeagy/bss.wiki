##### ORM Simplified
BSS includes a joinless ORM, the anti-JPA. This will not prescribe your object structure, your caching layer(s), your transaction strategies, or lock you into any kind of framework. It can work on vanilla POJO's if a simple convention is followed. Annotations can be used to stray from convention.

**Convention -> Table is in lower_snake_case, POJO in CamelCase. Primary Key is first/top field. Zero-parameter constructor. Primitive fields are non-null columns. Transient fields ignored.**

BetterSqlMapper usage:
``` java
BetterSqlMapper sqlMapper = BetterSqlMapper.fromDefaults();

TestBean bean = new TestBean(null, Long.MAX_VALUE, "test string", Timestamp.from(Instant.now()));
TestBean result = sqlMapper.insert(connection, bean);
assertNotNull(result.getTestKey());

result = sqlMapper.find(connection, result.getTestKey(), TestBean.class);
assertThat(result.getSomeString(), equalTo(bean.getSomeString()));

sqlMapper.update(connection, new TestBean(result.getTestKey(), bean.getSomeLong(), "changed string", bean.getSomeDtm()));

result = sqlMapper.find(connection, result.getTestKey(), TestBean.class);
assertThat(result.getSomeString(), not(equalTo(bean.getSomeString())));

sqlMapper.delete(connection, result);

result = sqlMapper.find(connection, result.getTestKey(), TestBean.class);
assertNull(result);
```

Additionally there is a fluent select API to allow you to use any query and have the results automagically map to a POJO for you. You just have to supply the query, and (maybe) bind your parameters. This allows more than vanilla CRUD but without adding a super complicated query API. The statement is arbitrary, as long as the result set columns match your POJO.

```java
String select = "SELECT * FROM test_bean WHERE some_dtm < :dtm";
List<TestBean> beanList = sqlMapper.select(select, TestBean.class)
    .bind(ps -> ps.setTimestamp("dtm", Instant.now()))
    .list(connection);
assertThat(beanList, not(empty()));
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

Example POJO:
``` java
import java.sql.Timestamp;

public class TestBean {
    private Long testKey;
    private long someLong;
    private String someString;
    private Timestamp someDtm;

    private TestBean() { }
    public TestBean(Long testKey, long someLong, String someString, Timestamp someDtm) {
        this.testKey = testKey;
        this.someLong = someLong;
        this.someString = someString;
        this.someDtm = someDtm;
    }
    public Long getTestKey() { return testKey; }
    public long getSomeLong() { return someLong; }
    public String getSomeString() { return someString; }
    public Timestamp getSomeDtm() { return someDtm; }
}
```

Annotation example:
``` java
import java.sql.Timestamp;

@Table(name = "test_bean")
public class AnnotatedTestBean {
    @Column(name="some_long") private long legacyLong;
    @Column(name="some_string") private String legacyString;
    @Column(name="some_dtm") private Timestamp legacyTimestamp;
    @Id @Column(name="test_key") private Long legacyKey;

    private AnnotatedTestBean() { }
    public AnnotatedTestBean(Long legacyKey, long legacyLong, String legacyString, Timestamp legacyTimestamp) {
        this.legacyKey = legacyKey;
        this.legacyLong = legacyLong;
        this.legacyString = legacyString;
        this.legacyTimestamp = legacyTimestamp;
    }
    public Long getLegacyKey() { return legacyKey; }
    public long getLegacyLong() { return legacyLong; }
    public String getLegacyString() { return legacyString; }
    public Timestamp getLegacyTimestamp() { return legacyTimestamp; }
}
```