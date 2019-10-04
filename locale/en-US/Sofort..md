Sofort (also known as Pay Now., Online Bank Transfer., formerly known as SOFORT, SOFORTÜBERWEISUNG) is an online direct payment method provided by Klarna. Sofort uses online banking systems established by banks and acts as an intermediary between an online shop and a consumer's online banking account.

# Sofort. Configuration
To configure your Sofort payments, please contact [Crédit Agricole Support](Contact-Information). Available Sofort-specific settings are listed below.

## Payment Action
Sofort transactions allow only payment action **Purchase,** which triggers the transaction type **debit** for payment method Sofort.

Successful transactions (i.e. payments for orders) are captured/invoiced automatically and do not have to be confirmed manually.  

## Descriptor
The descriptor is the text representing an order on the consumer's bank statement issued by their bank. It provides information for the consumer, as it associates a specific debit on the consumer's account with the respective purchase in your shop.

* For Sofort, each request/response *must* contain the descriptor. The app ensures that the descriptor is sent with each request/response.
* By default, the descriptor text consists of the first 9 characters of the shop name and the order number.  
  * To modify the descriptor, contact [Crédit Agricole Support](Contact-Information).
  * Allowed characters: ``umlaut``, ``0-9``,``a-z``,``A-Z``, `` ``, ``+``, ``,``, ``-``, ``.``  
  * Max. length: 27 characters.

# Post-Processing Operations
Post-processing operations, such as refund, are currently not supported by the Crédit Agricole Shopify App. Use the Portail Smartpaiement Chargement des données en cours to execute post-processing operations.  
