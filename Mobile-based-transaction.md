The usage example shown in this section is a demonstration of how to initiate a mobile based transaction. A mobile transaction is a transaction made using mobile money i.e. Using EcoCash, TeleCash, or OneMoney.

> Note: Mobile based transactions currently only work for Ecocash with Econet numbers

As shown below, create an instance of `Paynow` associated with the integration ID and integration key as supplied by Paynow. The Paynow object you create can be used for multiple transactions.

```java
Paynow paynow = new Paynow("<INTEGRATION_ID>", "<INTEGRATION_KEY>");
```

Create a new payment using the `createPayment(...)` method that requires a reference and email address of the user making the payment. These two arguments are required for a mobile based transaction otherwise an exception will be thrown when submitting the transaction initiation. You can also optionally set the description of the cart which will be shown to the user at the Paynow website, otherwise a default description will be used.
 
```java
Payment payment = paynow.createPayment("Invoice 32", "user@example.com");
```

Adding items to the cart is the same as in web based transactions.

```java
// Passing in the name of the item and the price of the item
payment.addToCart("Bananas", 2.5);
payment.addToCart("Apples", 1.0);
```

Once you're done building up your cart and you're finally ready to submit the payment request, initiate the transaction by submitting it to Paynow. This is done by calling the `submitMobileTransaction(Payment payment) ` method on the Paynow object you created, passing the Payment object you created earlier as an argument, the phone number of the user, and the mobile money payment method. 

```java
MobileInitResponse response = paynow.submitMobileTransaction(payment, "0771234567", MobileMoneyMethod.ECOCASH);
```

The method will return an instance of the `MobileInitResponse` class. The `MobileInitResponse` object returned will contain parsed information about the response from Paynow. Among this information will be the instructions for your customer on how to make the payment on their mobile phone.

If the request was successful, you should consider saving the poll URL sent from Paynow in your database so that you can use it later to check if the transaction has been paid. To tell if the request was successful, check the success status of the transaction by calling the `isRequestSuccess()` method.

```java
if (response.isRequestSuccess()) {   
    // Get the instructions to show to the user
    String instructions  = response.instructions();

    // Get the poll URL of the transaction
    String pollUrl = response.getPollUrl();
} else {
    // Ahhhhhhhhhhhhhhh
    // *freak out*
}
```