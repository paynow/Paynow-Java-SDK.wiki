The following is a full usage example for web based transactions. A mobile transaction is similar but with a few differences. See [this page](https://github.com/paynow/Paynow-Java-SDK/wiki/Mobile-based-transaction) for details on how to make a mobile transaction.

```java
// MakingFirstPayment.java
import zw.co.paynow.core.*;
import zw.co.paynow.core.Paynow;
import zw.co.paynow.core.Payment;

public class MakingFirstPayment {

    public static void main(String[] args) {
        Paynow paynow = new Paynow("<INTEGRATION_ID>", "<INTEGRATION_KEY>");

        Payment payment = paynow.createPayment("Invoice 35");

        // Passing in the name of the item and the price of the item
        payment.addToCart("Bananas", 2.5);
        payment.addToCart("Apples", 3.4);

        //Initiating the transaction
        WebInitResponse response = paynow.submitWebTransaction(payment);

        if (response.isRequestSuccess()) {
            // Get the url to redirect the user to so they can make payment
            String link = response.getRedirectURL();

            // Get the poll url of the transaction
            String pollUrl = response.getPollUrl();

            //checking if the payment has been paid
            StatusResponse status = paynow.pollTransaction(pollUrl);

            if (status.isPaid()) {
                // Yay! Transaction was paid for
            } else {
                System.out.println("Why you no pay?");
            }

        } else {
            // Something went wrong
            System.out.println(response.getErrors());
        }
    }

}
```