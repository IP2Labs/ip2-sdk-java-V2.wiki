Payments have the following functionality

1.	Request payment which enables a business to request and accept payment from its customers 
2.	Deposit payments which enables a business to deposit money onto a customer’s account. 

To execute a payment transaction , do the following 
####Create gateway 


   ` IP2Gateway gateway = new IP2Gateway( Environment environment, String userKey, String pass, String accountId, String subscriptionId)`

#####Add Timeout to your request

  `  gateway.setReadTimeout(int readTimeout, TimeUnit timeUnit);`
    `gateway.setConnectTimeout(int connectTimeout, TimeUnit timeUnit);`

####Add payment parameters 
    //Payment  Params 

              PaymentMethodReference paymentRef = new PaymentRef();
              ChannelReference channelRef = new ChannelRef();
              ProductReference productRef = new ProductRef();
              MetaDataReference metaDataRef = new MetaDataRef();
              RequestParams requestPar = new RequestPar();
              RequestReference requestRef = new RequestRef();

              requestPar.setBatchId(IP2GatewayUtils.generateUUID());
              requestPar.setRequestId(IP2GatewayUtils.generateUUID());

              //the payment method Id
              requestPar.setPaymentMethodId("");
              requestPar.setProductId("");
              requestPar.setAmount("500");
              requestPar.setCurrencyCode("UGX");
              requestPar.setCountryCode("256");
              requestPar.setMemo("Airtime buy");
              requestPar.setChannelId("USSD");
              requestPar.setCustomerId("488993");

              HashMap<String, String> chanMap = new HashMap<String, String>();
              chanMap.put("AppId", "USSD9598894");
              chanMap.put("DeviceType", "Techno");
        
              channelRef.setChannelReference(chanMap);
        
              HashMap<String, String> paymentMap = new HashMap<String, String>();
              payMap.put("SrcMsisdn", "256706829949");
              payMap.put("DstMsisdn", "256706493907");
        
        
              paymentRef.setPaymentReference(paymentMap);
            
####Create the payment request 

        `TransactionRequest request = new TransactionRequest();`
        `request.setChannelReference(channelRef);`
        `request.setPaymentMethodRefrence(paymentRef);`
        `request.setProductReference(productRef);`
        `request.setMetaDataReference(metaDataRef);`
        `request.setRequestParams(requestPar);`
        `request.setRequestReference(requestRef);`

####Execute the request 
Use request payment function to ask a user to pay you 

    //try {
			gateway.requestCredit(request, new ResponseHandler() {
				
				@Override
				public void callback(Response response) {
					int responseCode = response.getResponseCode();
                                        00- Success
				}
			});
		} catch (IP2GatewayException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}

Use deposit function to add money to your users account  

    //gateWay.requestDebit(request);

####Set a response listener on the request
        gateWay.setResponseListener(new ResponseHandler() {
			
			@Override
			public void callback(Response response) {
				
				//if response.getStatusCode() === 0 ->Ok
			}
		});
###Instant Payment notification 
The payment process on IP2 is asynchronous and in instances where user approval is required may take minutes to complete. 
We call you back after a payment has been completed 

    ///Sample code for IPN  