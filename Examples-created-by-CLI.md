### Simple get - SimpleComponentTest.testSimpleGet()
``
        given().
                spec(requestSpec).
                contentType(ContentType.JSON).
        when().
                get("/customers/1").
        then().assertThat().
                statusCode(200).
                body("customer.firstname", equalTo("Jane")).
                body("customer.lastname", equalTo("Smith"));
``