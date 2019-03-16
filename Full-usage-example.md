The following is a full usage example for web based transactions.

```java
// MakingFirstPayment.java
import zw.co.paynow.core.*;
import zw.co.paynow.core.Paynow;
import zw.co.paynow.core.Payment;

public class MakingFirstPayment {

    public static void main(String[] args) {
        Paynow paynow = new Paynow("INTEGRATION_ID", "INTEGRATION_KEY");

        Payment payment = paynow.createPayment("Invoice 35");
    
        // Passing in the name of the item and the price of the item
        payment.add("Bananas", 2.5);
        payment.add("Apples", 3.4);
        
        //Initiating the transaction
        InitResponse response = paynow.send(payment);

        if (response.success()) {   
            // Get the url to redirect the user to so they can make payment
            String link = response.redirectLink();
            
            // Get the poll url of the transaction
            String pollUrl = response.pollUrl(); 

            //checking if the payment has been paid
            StatusResponse status = paynow.pollTransaction(pollUrl);
            
            if (status.paid()) {
              // Yay! Transaction was paid for
            } else {
              System.out.println("Why you no pay?");
            }

        } else {
            // Something went wrong
              System.out.println(response.error());
        }
    }

}
```