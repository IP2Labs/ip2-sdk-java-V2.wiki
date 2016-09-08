#### Create IP2Gateway
IP2Gateway gateway = new IP2Gateway(Environment.SANDBOX, userKey, password, accountId, subscriptionId);

#### Get credit transaction details
        // get particular transaction detail
        gateway.getCreditTransaction(transactionId);

        // get transaction details
	gateway.getCreditTransactionsByDate(earlerDate, laterDate, offset, count);

#### Get debit transaction details

        // get particular transaction detail
        gateway.getDebitTransaction(transactionId);

        // get transaction details
	gateway.getDebitTransactionsByDate(earlerDate, laterDate, offset, count);

#### Get account details

       gateWay.getAccount();

#### Set response listener
    gateWay.setResponseListener(new ResponseHandler() {
			
		@Override
		public void callback(Response response) {
		
		   // if response.getStatusCode() == 0 => Ok
		}
	});