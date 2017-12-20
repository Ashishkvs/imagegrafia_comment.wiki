Welcome to the imagegrafia_comment wiki!
spring java based configuration

##################### PropertyConfiguration

@Configuration
@PropertySource({"classpath:staticProperty/variable.properties"})
public class PropertiesConfig {
	@Bean
	public static PropertySourcesPlaceholderConfigurer propertySourcesPlaceholderConfigurer(){
	return new PropertySourcesPlaceholderConfigurer();
	}

}
##############Bean Configuration

#################DATABASE CONFIGURATION

@Configuration
public class DatabaseConfig {
	//config based on database.properties
	
	@Value("${driverClassName}")
	private String driverClassName;
	
	@Value("${url}")
	private String url;
	
	@Value("${userName}")
	private String userName;
	
	@Value("${password}")
	private String password;
	
	@Value("${name}")
	private String name;
	
	
	@Bean
	public DataSource dataSourceBean(){

		DriverManagerDataSource dataSource=new DriverManagerDataSource();
		dataSource.setDriverClassName(driverClassName);
		dataSource.setUrl(url);
		dataSource.setUsername(userName);
		dataSource.setPassword(password);
		
		return dataSource;
		
	}
	
	@Bean
	public static PropertyPlaceholderConfigurer placeholderConfigurer(){
		
		PropertyPlaceholderConfigurer placeholderConfigurer=new PropertyPlaceholderConfigurer();
		
		Resource resource=new ClassPathResource("com/datazi/config/database.properties");
		
		placeholderConfigurer.setLocation(resource);
		
		return placeholderConfigurer;
	}
}

############DATABASE.properties
driverClassName=oracle.jdbc.driver.OracleDriver
url=jdbc:oracle:thin:@localhost:1521:XE
userName=plsql
password=ashish
name=Ashish Yadhuvanshi
email=ashas@gmail.com