## Customizing the Payment Form 

You can customize the style of the payment form by sending the public URL of your CSS file to [merchant support](Contact-Information), who update the configuration for you. Your style of choice is displayed immediately after the update.

*Note: The Credit Card payment form cannot be customized.*

### CSS File Elements

* ``body``
* ``#logo``
* ``.paymentmethodheader``
* ``.headerandfooter``
* ``.paymentmethodbody``
* ``.paymentbtn``
* ``.paymentbtn:hover``
* ``#cancelbtn``
* ``#cancelbtn:hover``

*Note: Any elements other than those listed are removed from the payment form.*

The following fonts are available:

* ``font-family: Times New Roman;``
* ``font-family: Avenir;``
* ``font-family: Verdana;``
* ``font-family: Tahoma;``
* ``font-family: Century Gothic;``
* ``font-family: Tahoma;``
* ``font-family: Comic Sans MS;``
* ``font-family: Courier New;``
* ``font-family: Champagne and Limousines;``
* ``font-family: Bahamah;``
* ``font-family: Am Sans;``
* ``font-family: Antigoni;``
* ``font-family: Brisk;``
* ``font-family: TeX Gyre Adventor;``
* ``font-family: Roboto;``
* ``font-family: Open Sans;``

### CSS File Example

```
#logo {
    background-image: url('https://raw.githubusercontent.com/wirecard/paymentSDK-php/master/examples/assets/img/Credit_Agricole_logo.png');
    background-repeat: no-repeat;
    height: 100px;
    width: 100%;
    background-size:auto 100%;
}

body {
    background-color:lightblue;
    font-family: "Times New Roman", sans-serif;
    color: blue !important;
}

.paymentmethodheader {
    background-color: lightyellow;
    color: blue !important;
}

.paymentmethodbody {
    background-color: lightyellow;
}

.headerandfooter {
    background-color: lightyellow !important;
}

.paymentbtn {
    color: blue !important;
    background-color: yellow;
}

.paymentbtn {
    background-color: yellowgreen;
}

#cancelbtn {
    color:pink;
    background-color: violet;
}
```
