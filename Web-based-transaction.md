The usage example shown in this section is a demonstration of how to initiate a web based transaction.

A web based transaction is a transaction made over the web, via the Paynow website. Many forms of payments are accepted including ZIPIT, VPayments, MasterCard and VISA.

As shown below, create an instance of `Paynow` associated with the integration ID and integration key as supplied by Paynow. The Paynow object you create can be used for multiple transactions.

```java
Paynow paynow = new Paynow("INTEGRATION_ID", "INTEGRATION_KEY");
```

After creating the Paynow object, optionally set the result and return URLs. The return URL can be set at later stages, for example, you might want to do this if you want to pass data to the return url ( the merchantReference of the transaction as shown below).

```java
paynow.setResultUrl("http://example.com/gateways/paynow/update");
paynow.setReturnUrl("http://example.com/return?gateway=paynow&merchantReference=1234");
```

Create a new payment using any of the `createPayment(...)` methods, passing in the merchantReference for that payment (e.g invoice id, or anything that you can use to identify the transaction). For web based transactions, only the merchantReference is required when creating the Payment object.

```java
Payment payment = paynow.createPayment("Invoice 35");
```

You can then start adding items to the payment cart

```java
// Passing in the name of the item and the price of the item
payment.add("Bananas", 2.5);
payment.add("Apples", 3.4);
```

Once you're done building up your cart and you're finally ready to submit the payment to Paynow, initiate the transaction. This is done by calling the `send(Payment payment)` method using the `Paynow` object you created, passing the `Payment` object you created as an argument.

```java
// Save the response from paynow in a variable
InitResponse response = paynow.send(payment);
```

The send method will return an instance of the `InitResponse` class. The InitResponse object returned will contain information about the response from Paynow like whether the transaction initiation request was successful or not. For example, if it was successful, it contains the URL to redirect the user to, so they can make the payment.

If the request was successful, you should consider saving the poll URL sent from Paynow in your database. To tell if the request was successful, check the success status of the transaction by calling the `success()` method.

```java
InitResponse response = paynow.send(payment);

if (response.success()) {   
    // Get the url to redirect the user to so they can make payment
    String link = response.redirectLink();
    
    // Get the poll URL of the transaction
    String pollUrl = response.pollUrl(); 
}
```