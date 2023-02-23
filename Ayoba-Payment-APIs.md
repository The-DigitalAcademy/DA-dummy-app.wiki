# Start a Payment - Ozow
`Ayoba.startPayment(method, amount, currency, description)`


### Starts a payment transaction.

| Parameters | |
| --------------- | --------------- |
| method | **String**: payment method (ie, "Ozow")|
| amount | **Number**: amount of the transaction (Must be > 0) |
| currency | **String**: currency of the transaction (ie, "ZAR") |
| description | **String**: description of the transaction (optional) |

**startPayment function on Ayoba _microapp.js_ file**:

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

**The payment parameters should be from the input on the HTML file, with a matching id to get the element value:**
```
<label for="pm">Payment Method:</label>
<input type="text" id="pm" name="pm">

<label for="currency">Currency:</label>
<input type="text" id="currency" name="currency">

<label for="amount">Amount:</label>
<input type="text" id="amount" name="amount" min="1">

<label for="description">Description:</label>
<input type="text" id="description" name="description">

```
**Trigger payment function:**

```
<button type="button"onclick="startPayment()">Start payment</button>
```
# Payment Status Changed

`onPaymentStatusChanged(transactionId, status, error)`

| Parameters | |
| --------------- | --------------- |
| transactionId | **String**: Id of the transaction|
| status | **String**: Status of the transaction:   `Pending`  `Success`  `Failure`  `Unknown` |
| error | **String**: Error message:   `InvalidMicroAppMsidsn`  `InvalidCurrency`  `InvalidPaymentMethod` `MicroAppUserNotMomoEnabledException` `MicroAppPendingPaymentException` `ServerError` |

**onPaymentStatusChanged function on Ayoba _microapp.js_ file**:

```
function onPaymentStatusChanged(transactionId, status, error) {
    let res = `Transaction ID:  ${transactionId}  Status:  ${status} Error: ${error} `;
     document.getElementById("txtPaymentStatusChanged").textContent = res;
}
```
**Show payment status on HTML textarea element:**

```
<label for="txtPaymentStatusChanged">Payment Status:</label>
<textarea id="txtPaymentStatusChanged" name="payment_status" rows="4" cols="50">
</textarea>
```