# Getting a JNDI datasource to work in weblogic 12c:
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

***
# Calling a PL/SQL package in java :
`Connection conn = null;
CallableStatement cStmt = null;
MyResponseVO myResponseVO = null;
		
		/** PL/SQL package sample **/
		String PACKAGE_CALL = "? := MY_PKG_NAME.MY_STORED_PROC(?,?,?);";
		
		StringBuffer buffer = new StringBuffer(200);
        buffer.append("DECLARE\n");
        buffer.append("BEGIN\n");
        buffer.append(PACKAGE_CALL).append("\n");
        buffer.append("END;");

		try {
			conn = dataSource.getConnection();
			cStmt = conn.prepareCall(buffer.toString());
			cStmt.registerOutParameter(1, Types.VARCHAR);
			cStmt.setNull(1, Types.VARCHAR);
			/** input param **/
			cStmt.setInt(2, Integer.parseInt(myRequest.getEmpId()));
			
			cStmt.registerOutParameter(3, Types.VARCHAR);
			cStmt.setNull(3, Types.VARCHAR);
			
			cStmt.registerOutParameter(4, Types.VARCHAR);
			cStmt.setNull(4, Types.VARCHAR);
			
			cStmt.executeUpdate();
			
			/** these will be the errors if there are any while creating employee 
			 *  errors like Validation errors 
			 *   
			 **/
			String errorOpVal = cStmt.getString(3);
			/** if everything is good we should get back a list of employee id **/
			String successOpVal = cStmt.getString(4);
		`