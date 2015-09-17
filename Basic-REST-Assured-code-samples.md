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
    Response response =
            given().
                    spec(requestSpec).
                    body(customer).
            when().
                    post("/customers/");