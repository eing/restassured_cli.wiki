### SampleComponentTest.testSimpleGet() 
    given().
            spec(requestSpec).
            contentType(ContentType.JSON).
    when().
            get("/customers/1").
    then().assertThat().
            statusCode(200).
            body("customer.firstname", equalTo("Jane")).
            body("customer.lastname", equalTo("Smith"));

### SampleComponentTest.testObjectSerialization() 
    Customer customer = new Customer();
    customer.setFirstname("Jane");
    customer.setLastname("Smith");
    given().
            spec(requestSpec).
            body(customer).
    when().
            post("/customers/");

### SampleComponentTest.testObjectDeserialization()
    Customer customer =
        given().
            spec(requestSpec).
        when().
            get("/customers/3").
        then().assertThat().
            extract().jsonPath().getObject("customer", Customer.class);

### SampleComponentTest.testGetListOfAllPhones()
    Response resp = given().spec(requestSpec).get("/customers/4");
    List<HashMap> phones = from(resp.asString()).getList("customer.phone", HashMap.class);

### SampleComponentTest.testGetOnlyWorkPhones()
    Response resp = given().spec(requestSpec).get("/customers/4");
    List<Map> phones = from(resp.asString()).get("customer.phone.findAll { phone-> phone.type == \"work\" }");
Or

    // SampleComponentTest.testComplexAssertionsUsingGroovyClosures()
    List<HashMap> phones =
            given().
                    spec(requestSpec).
            when().
                    get("/customers/5").
            then().
                    extract().jsonPath().get("customer.phone.findAll { phone -> phone.type == \"work\" }");