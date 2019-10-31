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


***
# maven wrapper project to compile and build a war and then run a separate project to create EAR file:
EAR project 						C:\construction\zzz\eclipse_latest_version_wksp\PromoAPI_EAR4
wrapper project						C:\construction\zzz\eclipse_latest_version_wksp\SpringBootWrapper

---------------------------------------------------------------------------------------------------------------------------------------
define a wrapper maven project with below pom:
( removed the header content of pom BUT below is the ONLY content of this wrapper project )
( NOTE this has a maven profile )   
To run this use the command : clean install -Pwrap
Wrapper project location :
C:\construction\zzz\eclipse_latest_version_wksp\SpringBootWrapper

Notes about entries in modules :
#1
<module>..\..\git_code\jun_12_2019\rpmws</module>

It looks for a project at following location :
C:\construction\zzz\git_code\jun_12_2019\rpmws
( the above is the location of a standard spring boot project .
Only difference is rather than create a jar it will create a war 
The wrapper pom will compile and build the war . ( so rather than build the war by going to the project this wrapper does it in single command )

#2
<module>..\SpringBootEarVer1</module>
This will go and lookup the project located at following location:


The ear file has this pom and two additional files :
C:\construction\zzz\eclipse_latest_version_wksp\SpringBootEarVer1\src\main\application\META-INF\application.xml
C:\construction\zzz\eclipse_latest_version_wksp\SpringBootEarVer1\src\main\application\META-INF\weblogic-application.xml

Nothing special in these files 
and here is its pom.xml:
---------------------------------------------------------------------------------------------------------------------------------------
<project>
	<modelVersion>4.0.0</modelVersion>

	

	<groupId>com.coles.merch</groupId>
	<artifactId>rpmws</artifactId>
	<packaging>ear</packaging>
	<version>3.0</version>

	<dependencies>
		<!-- web and ejb modules -->
		<!-- <dependency> <groupId>org.example.mvnearplg</groupId> <artifactId>ejb</artifactId> 
			<version>1.0</version> <type>ejb</type> </dependency> -->
		<dependency>
			<!-- <groupId>groupTest</groupId> <artifactId>artifactTest</artifactId> 
				<version>0.0.1-SNAPSHOT</version> -->
			<groupId>com.coles.merch</groupId>
			<artifactId>PromoAPI</artifactId>
			<version>0.0.3-SNAPSHOT</version>
			<type>war</type>
		</dependency>
	</dependencies>



	<build>
		<plugins>
			<plugin>
				<groupId>org.apache.maven.plugins</groupId>
				<artifactId>maven-ear-plugin</artifactId>
				<version>3.0.1</version>
				<!-- configuring the ear plugin -->
				<configuration>
					<!-- we can control what is generated in the application.xml - like 
						in our case we wanted version="5" to be present in application.xml . This 
						is why we have specified below <version> -->
					<version>5</version>
					<modules>
						<webModule>
							<!-- <groupId>groupTest</groupId> <artifactId>artifactTest</artifactId> -->
							<groupId>com.coles.merch</groupId>
							<!-- <artifactId>swaggerEx5</artifactId> -->
							<artifactId>PromoAPI</artifactId>
						</webModule>
						<!-- <ejbModule> <groupId>org.example.mvnearplg</groupId> <artifactId>ejb</artifactId> 
							</ejbModule> -->
					</modules>
				</configuration>
			</plugin>
		</plugins>
	</build>
</project>
--------------------------------------------------------------------------------------------------------------------------------------


	<profiles>   
		<profile>
			<id>wrap</id>
			<properties>
				<maven.test.skip>true</maven.test.skip> 
			</properties>
			<modules>
				<module>..\..\git_code\jun_12_2019\rpmws</module>
				<module>..\SpringBootEarVer1</module>
			</modules>
		</profile> 
	</profiles>
---------------------------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------------------------------------------------


