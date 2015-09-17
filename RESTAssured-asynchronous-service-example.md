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