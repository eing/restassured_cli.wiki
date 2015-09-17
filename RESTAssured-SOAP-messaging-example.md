### SampleComponentTest.testSOAPMessage()

    public void testSOAPMessage() throws Exception {
        /*
        Construct SOAP Request Message instead of hardcoding as a string which is error prone:
        <SOAP-ENV:Envelope xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/">
            <SOAP-ENV:Header/>
            <SOAP-ENV:Body xmlns:ns2="http://namespace2.com">
                <n2:GetVendor>
                    <n2:id>1290</n2:id>
                </n2:GetVendor>
            </SOAP-ENV:Body>
        </SOAP-ENV:Envelope>
         */
        MessageFactory messageFactory = MessageFactory.newInstance();
        SOAPMessage soapMessage = messageFactory.createMessage();
        SOAPPart soapPart = soapMessage.getSOAPPart();
        SOAPEnvelope envelope = soapPart.getEnvelope();
        SOAPBody soapBody = envelope.getBody();

        // Add namespace declarations
        soapBody.addNamespaceDeclaration("ns2", "http://namespace2.com");

        SOAPElement vendorElement = soapBody.addChildElement("Vendor", "ns2");
        vendorElement.addChildElement("id", "ns2").addTextNode("1290");
        soapMessage.saveChanges();

        ByteArrayOutputStream out = new ByteArrayOutputStream();
        soapMessage.writeTo(out);
        String soapMessageInText = new String(out.toByteArray());

        /* Stubbed response (from WireMock)
        <SOAP-ENV:Envelope xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/">
            <SOAP-ENV:Header/>
            <SOAP-ENV:Body xmlns:ns2="http://namespace2.com">
                <ns2:Vendor>
                    <ns2:id>1290</ns2:id>
                    <ns2:name>John Smith</ns2:name>
                    <ns2:phone>650-222-3333</ns2:phone>
                </ns2:Vendor>
            </SOAP-ENV:Body>
        </SOAP-ENV:Envelope>
         */

        //@formatter:off
        response = given().
                config(RestAssuredConfig.newConfig().
                        xmlConfig(XmlConfig.xmlConfig().
                                namespaceAware(true).
                                declareNamespace("ns2", "http://namespace2.com"))).
                spec(requestSpec).
                header("SOAPAction", "http://localhost/getVendor").
                contentType("application/soap+xml; charset=UTF-8;").
                body(soapMessageInText).
        when().
                post("/v1/vendors").
        then().assertThat().
                contentType(ContentType.XML).
                statusCode(200).
                extract().response();
        //@formatter:off

        // One way to assert
        String responseString = response.asString();
        String vendorName = new XmlPath(responseString).getString("Envelope.Body.Vendor.name");
        assertThat(vendorName, is("John Smith"));

        // Another way to assert
        vendorName = XmlPath.with(responseString).get("Envelope.Body.Vendor.name");
        assertThat(vendorName, is("John Smith"));
    }