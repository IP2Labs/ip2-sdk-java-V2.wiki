To execute a commerce request, do the following.
###Create IP2Gateway
``IP2Gateway gateway = new IP2Gateway(Environment.SANDBOX, userkey, password, subscriptionId, accountId);``

###Get products
``gateway.getProducts(offset, count);``

###Get payment methods
``gateWay.getPaymentMethods(offset, count);``

###Prepare and add commerce parameters
    `PaymentMethodReference paymentRef = new PaymentRef();`
        `ChannelReference channelRef = new ChannelRef();`
        `ProductReference productRef = new ProductRef();`
        `MetaDataReference metaDataRef = new MetaDataRef();`
        `RequestParams requestPar = new RequestPar();`
        `RequestReference requestRef = new RequestRef();`

        `//set request parameters`
        `requestPar.setBatchId(IP2GatewayUtils.generateUUID());`
        `requestPar.setRequestId(IP2GatewayUtils.generateUUID());`
        `requestPar.setPaymentMethodId("IP2WALLETUG");`
        `requestPar.setProductId("AIRTELBUNDLESUG");`
        `requestPar.setAmount("500");`
        `requestPar.setCurrencyCode("UGX");`
        `requestPar.setCountryCode("256");`
        `requestPar.setMemo("Airtime buy");`
        `requestPar.setChannelId("USSD");`
        `requestPar.setCustomerId("488993");`

        `//set payment reference`

        `HashMap<String, String> payMap = new HashMap<String, String>();`
        `payMap.put("SrcMsisdn", "256706829949");`
        `payMap.put("DstMsisdn", "256706493907");`
        
        
        `paymentRef.setPaymentReference(payMap);`

        `//set product reference`
        `HashMap<String, String> prodMap = new HashMap<String, String>();`
        `prodMap.put("VoucherId", "8488399493");*/`
        `prodMap.put("MSISDN", "256778392429");`
        `prodMap.put("BundleCode", "DATA10");`
        `prodMap.put("Amount", "500");`
        
        `productRef.setProductReference(prodMap);`

###Create Transaction request

  TransactionRequest request = new TransactionRequest();
        request.setChannelReference(channelRef);
        request.setPaymentMethodRefrence(paymentRef);
        request.setProductReference(productRef);
        request.setMetaDataReference(metaDataRef);
        request.setRequestParams(requestPar);
        request.setRequestReference(requestRef);

###Execute the request
 ` gateWay.requestDebit(request);`

###Set response listener
  gateWay.setResponseListener(new ResponseHandler() {
			
			@Override
			public void callback(Response response) {
				
				//if response.getStatusCode() == 0 =>Ok
			}
		});