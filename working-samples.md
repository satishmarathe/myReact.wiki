Getting a JNDI datasource to work in weblogic 12c:
Define the two ( or as many ) JNDI datasources you have created in weblogic here in spring boot's **application.properties**

`spring.datasource.xyz.jndi-name=XYZDS`

`spring.datasource.test.jndi-name=TESTDS`


***
Now define a class to read and store these configurations:
`import javax.sql.DataSource;`

`import org.springframework.beans.factory.annotation.Value;`
`import org.springframework.context.annotation.Bean;`
`import org.springframework.context.annotation.Configuration;`
`import org.springframework.jdbc.datasource.lookup.JndiDataSourceLookup;`

@Configuration
public class DataSourceConfig {

	@Value( "${spring.datasource.xyz.jndi-name}" )
	private String xyzJndiName;

	@Value( "${spring.datasource.test.jndi-name}" )
	private String testJndiName;

	
	@Bean(name = "XyzDataSource")
	public DataSource getXyzDataSource() throws Exception {        
		JndiDataSourceLookup dataSourceLookup = new JndiDataSourceLookup();
		return dataSourceLookup.getDataSource(xyzJndiName);
	}   

	@Bean(name = "TestDataSource")
	public DataSource getTestDataSource() throws Exception {        
		JndiDataSourceLookup dataSourceLookup = new JndiDataSourceLookup();
		return dataSourceLookup.getDataSource(testJndiName);
	}`


***
Now in your actual DAO class we can use the datasource :
`import javax.sql.DataSource;`
`@Repository`
`public class SimplePromoDaoImpl implements SimplePromoDao {`

	@Autowired
	@Qualifier("XyzDataSource")
	DataSource dataSource;

	@Override
        public void createEmp(){
        Connection conn = null;
	conn = dataSource.getConnection();

        }
`