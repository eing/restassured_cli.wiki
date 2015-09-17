### SampleServiceIntegrationTest.testAsyncOperation()

    public void testAsyncOperation() throws Exception {
        /**
         * Typically an identifier is returned to the user on a batch process
         * so that you can use it to poll for its status.
         */
        //@formatter:off
        String batchId =
                given().
                    spec(requestSpec).
                when().
                        post("/batch").
                then().
                        statusCode(202).
                        extract().header("X-AX-TRANSACTIONID");
        //@formatter:on
        await().atMost(3, TimeUnit.SECONDS).until(batchActivityCompleted(batchId));
    }

    /**
     * Callback method for Java7. In Java8, you can code it inline in the test i.e.
     * await().atMost(3, TimeUnit.SECONDS).until(() -> batchActivityCompleted(batchId));
     * @param batchId batch job identifier to check status on
     * @return true if state is completed
     * @throws Exception
     */
    private Callable<Boolean> batchActivityCompleted(final String batchId) throws Exception {
        return new Callable<Boolean>() {
            public Boolean call() throws Exception {
                //@formatter:off
                String state =
                        given().
                            spec(requestSpec).
                        when().
                                get("/batch/{batchId}/status", batchId).
                        thenReturn().header("state");
                //@formatter:on
                return state.equals("COMPLETE");
            }
        };
    }

### Stubbing responses with WireMock
        // returns 202: request has been accepted for processing, but the processing has not been completed
        wireMockServer.
                givenThat(
                        any(urlMatching("/batch")).
                                willReturn(aResponse().
                                        withHeader("Content-Type", ContentType.JSON.toString()).
                                        withHeader("X-AX-TRANSACTIONID", "1290").
                                        withStatus(202)));
        // returns
        // 1. state:IN_PROGRESS in header for first and second requests
        // 2. state:COMPLETE in header on the third request
        wireMockServer.
                givenThat(
                        get(urlMatching("/batch/[0-9]+/status")).
                                inScenario("Get batch status").
                        whenScenarioStateIs(STARTED).
                                willReturn(aResponse().
                                    withStatus(200).
                                    withHeader("Content-Type", ContentType.JSON.toString()).
                                    withHeader("state", "IN_PROGRESS")).
                                willSetStateTo("Second get status attempt"));

        wireMockServer.
                givenThat(
                        get(urlMatching("/batch/[0-9]+/status")).
                                inScenario("Get batch status").
                        whenScenarioStateIs("Second get status attempt").
                                willReturn(aResponse().
                                        withStatus(200).
                                        withHeader("Content-Type", ContentType.JSON.toString()).
                                        withHeader("state", "IN_PROGRESS")).
                                willSetStateTo("Third get status attempt"));

        wireMockServer.
                givenThat(
                        get(urlMatching("/batch/[0-9]+/status")).
                                inScenario("Get batch status").
                        whenScenarioStateIs("Third get status attempt").
                                willReturn(aResponse().
                                        withStatus(200).
                                        withHeader("Content-Type", ContentType.JSON.toString()).
                                        withHeader("state", "COMPLETE")).
                                willSetStateTo("Batch activity completed"));