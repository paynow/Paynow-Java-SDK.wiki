The usage example shown in this section is a demonstration of how to initiate a mobile based transaction.

A mobile transaction is a transaction made using mobile money i.e. Using EcoCash, TeleCash, or OneMoney.

> Note: Mobile based transactions currently only work for Ecocash with Econet numbers

The usage example shown in this section is a demonstration of how to initiate and complete a mobile based transaction.

As shown below, create an instance of `Paynow` associated with the integration ID and integration key as supplied by Paynow. The Paynow object you create can be used for multiple transactions.

```java
Paynow paynow = new Paynow("INTEGRATION_ID", "INTEGRATION_KEY");
```

If you want to send an express (mobile) checkout request instead, when creating a payment you make a call to a `createPayment(...)` method that requires both the merchantReference and email address of the user making the payment. These two arguments are required for a mobile based transaction otherwise an exception will be thrown when submitting the payment. 

```java
Payment payment = paynow.createPayment("Invoice 32", "user@example.com");
```

Adding items to the cart is the same as in web based transactions.

```java
// Passing in the name of the item and the price of the item
payment.add("Bananas", 2.5);
payment.add("Apples", 3.4);
```

To submit the payment to Paynow for the transaction to be initiated, instead of using the `send(...)` method, call the the `sendMobile(...)` method using the Paynow object you created, passing the Payment object you created as an argument, the phone number of the user, and the mobile money payment method. 

```java
InitResponse response = paynow.sendMobile(payment, "0772XXXXXX", MobileMoneyMethod.ECOCASH)
```

With mobile money transactions, the same `InitResponse` class is used to create the response object, however, the `redirectLink()` method will not return anything. Rather, make use of the `instructions()` method which will contain instructions that should ideally be shown to the user instructing them how to make the payment on their mobile phone. 

```java

// Check if request was successful
if (response.success()) 
{   
    // Get the instructions to show to the user
    String instructions  = response.instructions();
    
    // Get the poll url (used to check the status of a transaction). You might want to save this in your DB
    String pollUrl = response.pollUrl(); 
    
} else {
    // Ahhhhhhhhhhhhhhh
    // *freak out*
}
```