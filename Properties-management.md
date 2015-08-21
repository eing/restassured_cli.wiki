## ServiceTestBase
ServiceTestBase can be used as a common base class for web services testing using [REST-Assured](https://github.com/jayway/rest-assured). Features include
* Configuration management
  * properties can be read from environment specific directories (supported environments are default, ci, qa, e2e, perf, production)
  * environment name can be set via -Dtargetenv="ci" with "qa" being the default environment
* Logger capability
* REST-Assured capabilities

### Step-by-Step Guide

* <b>Create a base class</b> that extends ServiceTestBase, to include additional capabilities specific to this test suite. Any utility functions should be in Helper classes in test-library module (and NOT in this class!)

```
/** 
 * Create a base class that extends ServiceTestBase for
 * properties, logger, and REST-Assured capabilities.
 */
public class SampleTestBase extends ServiceTestBase {
   /**
    * This base class contains capabilities common for all tests.
    * Any utility functions should be in Helper classes in test-library module and NOT in this class.
    */
    public SampleTestBase() {
        super(SampleConstant.PROPERTIES_FILE);
        // where test-library/SampleConstant.java contains:
        //    public static final String PROPERTIES_FILE = "/sample.properties";
    ...
}
```

  * <b>Create properties file</b> in default and the environment directories that tests will be executed in (e.g. ci, qa, e2e, perf)

```
src/main/resources
               |- /default/sample.properties  # properties common to all env
               |- /ci/sample.properties       # properties only for ci env
               |- /qa/sample.properties       # properties only for ci env
               |- /e2e/sample.properties      # properties only for e2e env

where src/main/resources/default/sample.properties:
	http.baseurl=http://example.com
	http.port=30249
and property file in all other environments can be empty if there are no differences. 
```

* <b>Create test</b> that extends the base class created in Step 1 

```
/**
 * Now all tests that extend SampleTestBase have business and generic capabilities.
 */ 
public class SampleComponentTest extends SampleTestBase {
    @Test(description="Simple get")
    public void testSimpleGet() {
        // logger instance comes free
        logger.debug("Use logger and not System.out");
        // ConfigManager (properties management) comes free
        String basePath = getConfigManager().getConfig("http.mybasepath"); 
        ...
```

* <b>Leverage REST-Assured capabilities</b> in tests

```
BaseConstant.java: property attribute keys you can use in your properties file
	/**
	 * http.baseurl and http.port are read in automatically
	 * and set in your requestSpecBuilder instance.
	 */ 
	public static final String HTTP_PROPERTY_BASEURL = "http.baseurl";
	public static final String HTTP_PROPERTY_PORT = "http.port";

ServiceTestBase.java: commonly used REST-Assured variables you can use in your tests
	/**
	 * Commonly used variables for REST-Assured comes free.
	 */ 
	public RequestSpecification requestSpec;
	public RequestSpecBuilder requestSpecBuilder;
	public Response response;
        public ResponseSpecification responseSpec;
	public ResponseSpecBuilder responseSpecBuilder;	
```