# Start a Payment - Ozow
`Ayoba.startPayment(method, amount, currency, description)`


### Starts a payment transaction.

| Paramters | |
| --------------- | --------------- |
| method | **String**: payment method (ie, "Ozow")|
| amount | **Number**: amount of the transaction |
| currency | **String**: currency of the transaction (ie, "ZAR") |
| description | **String**: description of the transaction (optional) |

**Function on Ayoba _microapp.js_ file**:

```
function startPayment() {
    var pm = document.getElementById("pm").value;
    var currency = document.getElementById("currency").value;
    var amount = parseInt(document.getElementById("amount").value);
    var description = document.getElementById("description").value;

    console.log(pm, amount, currency, description);

    Ayoba.startPayment(pm, amount, currency, description);
}
```

**The payment parameters should be from an input on the HTML file, with matching id to get the element value:**
```
<label for="fname">Payment Method:</label>
<input type="text" id="pm" name="pm">

<label for="fname">Currency:</label>
<input type="text" id="currency" name="currency">

<label for="fname">Amount:</label>
<input type="text" id="amount" name="amount">

<label for="fname">Description:</label>
<input type="text" id="description" name="description">

```
**Trigger payment function:**

```
<button type="button"onclick="startPayment()">Start payment</button>
```
# Payment Status Changed

`onPaymentStatusChanged(transactionId, status, error)`

| Paramters | |
| --------------- | --------------- |
| transactionId | **String**: Id of the transaction|
| status | **String**: Status of the transaction:   `Pending`  `Success`  `Failure`  `Unknown` |
| error | **String**: Error message:   `InvalidMicroAppMsidsn`  `InvalidCurrency`  `InvalidPaymentMethod` `MicroAppUserNotMomoEnabledException` `MicroAppPendingPaymentException` `ServerError` |