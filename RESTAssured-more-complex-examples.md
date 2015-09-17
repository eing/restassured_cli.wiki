### SampleComponentTest.testComplexAssertionsGetArrayItem()

    Phone phone =
            given().
                    spec(requestSpec).
            when().
                    get("/customers/4").
            then().
                    body("customer.phone.type", hasItems("work", "fax")).
                    extract().jsonPath().getObject("customer.phone[0]", Phone.class);

    assertThat(phone.getType(), is("work"));

### SampleComponentTest.testComplexAssertionsGetList()
    List<HashMap> phoneList =
            given().
                    spec(requestSpec).
            when().
                    get("/customers/4").
            then().
                    body("customer.phone.type", hasItems("work", "fax")).
                    extract().jsonPath().getList("customer.phone", HashMap.class);

    assertThat(phoneList.size(), Matchers.is(3));

    for (HashMap phone : phoneList) {
        logger.debug(phone.toString());
        String phoneNumber = phone.get("number").toString();
        switch (phoneNumber) {
            case "650-123-4566":
                assertThat(phone.get("type").toString(), is("work"));
                break;
            case "650-123-4567":
                assertThat(phone.get("type").toString(), is("work"));
                break;
            case "650-123-4568":
                assertThat(phone.get("type").toString(), is("fax"));
                break;
            default:
                Assert.fail(phoneNumber + "Did not match any of the expected phone numbers");
                break;
        }
    }

