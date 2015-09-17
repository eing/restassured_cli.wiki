### Stub response for simple get request

       /**
          Create a JSON response using JsonNodeFactory instead of hardcoding in string which is error prone.
          {
                "customer": {
                    "firstname": "Jane", "lastname": "Smith",
                    "phone": [
                        { "number": "650-123-4566", "type": "work" },
                        { "number": "650-123-4567", "type": "work" },
                        { "number": "650-123-4568", "type": "fax" } ],
                    "city": "Mountain View", "state": "CA", "zip": 94040 }
         }
         */
        ObjectNode phone1 = new ObjectNode(JsonNodeFactory.instance);
        phone1.put("number", "650-123-4566");
        phone1.put("type", "work");
        ObjectNode phone2 = new ObjectNode(JsonNodeFactory.instance);
        phone2.put("number", "650-123-4567");
        phone2.put("type", "work");
        ObjectNode phone3 = new ObjectNode(JsonNodeFactory.instance);
        phone3.put("number", "650-123-4568");
        phone3.put("type", "fax");
        ArrayList<ObjectNode> phones = new ArrayList<ObjectNode>();
        phones.add(phone1);
        phones.add(phone2);
        phones.add(phone3);
        ObjectNode customerJson = new ObjectNode(JsonNodeFactory.instance);
        customerJson.
                putObject("customer").
                put("firstname", "Jane").
                put("lastname", "Smith").
                putPOJO("phone", phones).
                put("city", "Mountain View").
                put("state", "CA").
                put("zip", 94040);
        // Stub response for SimpleGet
        wireMockServer.
                givenThat(
                        (any(urlMatching("/customers/[0-9]+")).
                                willReturn(aResponse().
                                        withHeader("Content-Type", ContentType.JSON.toString()).
                                        withStatus(200).
                                        withBody(customerJson.toString()))));

### Stub response for authentication request
        wireMockServer.
                givenThat(
                        (get(urlEqualTo("/auth")).
                                willReturn(aResponse().
                                        withHeader("Content-Type", ContentType.ANY.toString()).
                                        withHeader("JSESSIONID", "AS34979870H").
                                        withStatus(200))));

### Stub response for SOAP request
        MessageFactory messageFactory = MessageFactory.newInstance();
        SOAPMessage soapMessage = messageFactory.createMessage();
        SOAPPart soapPart = soapMessage.getSOAPPart();
        SOAPEnvelope envelope = soapPart.getEnvelope();
        SOAPBody soapBody = envelope.getBody();
        // Add namespace declarations
        soapBody.addNamespaceDeclaration("ns2", "http://namespace2.com");

        SOAPElement vendorElement = soapBody.addChildElement("Vendor", "ns2");
        vendorElement.addChildElement("id", "ns2").addTextNode("1290");
        vendorElement.addChildElement("name", "ns2").addTextNode("John Smith");
        vendorElement.addChildElement("phone", "ns2").addTextNode("650-222-3333");

        soapMessage.saveChanges();
        ByteArrayOutputStream out = new ByteArrayOutputStream();
        soapMessage.writeTo(out);
        String soapMessageInText = new String(out.toByteArray());

        wireMockServer.
                givenThat(
                        (post(urlEqualTo("/v1/vendors")).
                                willReturn(aResponse().
                                        withHeader("Content-Type", ContentType.XML.toString()).
                                        withBody(soapMessageInText).
                                        withStatus(200))));

### Stub response for all other requests (setting to lowest priority)
        wireMockServer.
                givenThat(
                        (any(urlPathMatching(".*")).atPriority(10).
                                willReturn(aResponse().
                                        withHeader("Content-Type", ContentType.ANY.toString()).
                                        withStatus(200))));


        