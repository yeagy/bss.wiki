This class is used internally by BetterSqlMapper. While I see limited use for this class outside of the BSS library, it can be a handy utility to generate SQL from your POJOs, saving yourself a couple hours of time and effort. Some syntax used in the table creation statement is postgres specific, and will likely need some simple replaces.

Supports both ? parameters and :named parameters.
``` java
BetterSqlGenerator GENERATOR = BetterSqlGenerator.fromDefaults();
TableData tableData = TableData.from(TestBean.class);
String insert = GENERATOR.generateInsertSqlTemplateNamed(tableData);
String select = GENERATOR.generateSelectSqlTemplate(tableData);
String update = GENERATOR.generateUpdateSqlTemplate(tableData);
String delete = GENERATOR.generateDeleteSqlTemplateNamed(tableData);
String create = GENERATOR.generateCreateStatement(tableData);
```
Would create:
``` sql
INSERT INTO test_bean (some_long, some_string, some_dtm) VALUES (:some_long, :some_string, :some_dtm)
SELECT test_key, some_long, some_string, some_dtm FROM test_bean WHERE test_key = ?
UPDATE test_bean SET some_long = ?, some_string = ?, some_dtm = ? WHERE test_key = ?
DELETE FROM test_bean WHERE test_key = :test_key
CREATE TABLE test_bean (
  test_key BIGINT PRIMARY KEY,
  some_long BIGINT NOT NULL,
  some_string VARCHAR,
  some_dtm TIMESTAMP
)
```
Example POJO:
``` java
import java.sql.Timestamp;

public class TestBean {
    @Id private Long testKey;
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