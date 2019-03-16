The usage example shown in this section is a demonstration of how to initiate a web based transaction. A web based transaction is made over the web, via the Paynow website. Many forms of payments are accepted including ZIPIT, VPayments, MasterCard and VISA.

As shown below, create an instance of `Paynow` associated with the integration ID and integration key as supplied by Paynow. The Paynow object you create can be used for multiple transactions.

```java
Paynow paynow = new Paynow("<INTEGRATION_ID>", "<INTEGRATION_KEY>");
```

After creating the `Paynow` object, optionally set the result and return URLs. 
Result URL is the URL on the merchant website where Paynow will post transaction results to.
Return URL is the URL on the merchant website the customer will be returned to after the transaction has been processed. If you do not specify a result and return URL, you will have to [poll for the status of your transaction](https://github.com/paynow/Paynow-Java-SDK/wiki/Checking-transaction-status) to check if the transaction is paid.

```java
paynow.setResultUrl("http://example.com/gateways/paynow/update");
paynow.setReturnUrl("http://example.com/return?gateway=paynow&merchantReference=1234");
```

Create a new payment using any of the `createPayment(...)` methods, while ensuring you pass your own unique reference for that payment (e.g invoice id, or anything that you can use to identify the transaction). For web based transactions, only this reference is required when creating the Payment object. If you also pass in the email address, Paynow will attempt to auto login the customer at the Paynow website using this email address if it is used with a registered account.

```java
Payment payment = paynow.createPayment("Invoice 35");
```

You can then start adding items to the payment cart

```java
// Passing in the name of the item and the price of the item
payment.addToCart("Bananas", 2.5);
payment.addToCart("Apples", 1.0);
```

Once you're done building up your cart and you're finally ready to submit the payment request, initiate the transaction by submitting it to Paynow. This is done by calling the `submitWebTransaction(Payment payment)` method on the `Paynow` object you created, passing the `Payment` object you created earlier as an argument. You can also optionally set the description of the cart which will be shown to the user at the Paynow website, otherwise a default description will be used. 

```java
payment.setCartDescription("Some custom description");//this is optional

// Save the response from paynow in a variable
WebInitResponse response = paynow.submitWebTransaction(payment);
```

The method will return an instance of the `WebInitResponse` class. The `WebInitResponse` object returned will contain parsed information about the response from Paynow. Among this information will be the redirect URL, and you should redirect the user to this URL on the Paynow website so that they can make the payment and then return to your website or application at the return URL you would have specified.

If the request was successful, you should consider saving the poll URL sent from Paynow in your database so that you can use it later to check if the transaction has been paid. To tell if the request was successful, check the success status of the transaction by calling the `isRequestSuccess()` method.

```java
if (response.isRequestSuccess()) {   
    // Get the url to redirect the user to so they can make payment
    String redirectUrl = response.getRedirectURL();
    
    // Get the poll URL of the transaction
    String pollUrl = response.getPollUrl();
} else {
    // Ahhhhhhhhhhhhhhh
    // *freak out*
}
```