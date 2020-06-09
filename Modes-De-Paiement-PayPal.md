PayPal est un service mondial de paiement en ligne qui traite les paiements en ligne et permet de transférer des fonds. C’est un portefeuille électronique qui permet aux consommateurs d’effectuer et de recevoir des paiements sans avoir à communiquer leurs coordonnées bancaires.

# Configuration PayPal
Pour configurer vos paiements PayPal, contactez le [support Crédit Agricole](Données-de-contact). Les paramètres spécifiques au mode de paiement PayPal disponibles sont listés ci-dessous.

## Action de paiement
Deux actions de paiement différentes sont possibles avec le mode de paiement PayPal :  

**1. Autorisation :** Les paiements des commandes ne sont pas capturés/facturés mais seulement autorisés par le consommateur, donc uniquement réservés. Pour les transactions de débit, vous devez confirmer/capturer le montant manuellement.
  * Cette action de paiement du mode de paiement PayPal déclenche le type de transaction **Autorisation.**
  * La commande créée aura le statut **Autorisé.**

**2. Achat :** Les paiements des commandes sont capturés/facturés automatiquement.
  * Cette action de paiement du mode de paiement PayPal déclenche le type de transaction **Achat.**
  * La commande créée aura le statut **En cours de traitement.**

## Panier de commande
Avec Paypal, le consommateur peut visualiser le contenu du panier de commande durant la finalisation de la commande. Pour activer cette option, cochez la case **Panier de commande.**

## Descripteur
Le descripteur est le texte décrivant une commande sur le relevé bancaire du consommateur émis par PayPal. Il fournit des informations sur le consommateur en reliant un achat dans votre boutique à un débit spécifique sur le compte du consommateur.  

* Si le descripteur est **Désactivé,** PayPal génère une entrée par défaut pour chaque achat.
* Si le descripteur est **Activé,** le texte du descripteur par défaut est composé des 9 premiers caractères du nom de la boutique et du numéro de commande.  
  * Pour modifier le descripteur, contactez le [support Crédit Agricole](Données-de-contact).
  * Caractères autorisés : ``voyelles infléchies``, ``0-9``,``a-z``,``A-Z``, `` ``, ``+``, ``,``, ``-``, ``.``
  * Longueur max. : 27 caractères.

Activez cette option pour envoyer le descripteur à chaque demande/réponse.

# Opérations de traitement ultérieur
Les opérations de traitement ultérieur, par exemple le remboursement, ne sont actuellement pas prises en charge par l’application Crédit Agricole Shopify. Utilisez le Portail Smartpaiement Chargement des données en cours pour effectuer les opérations de traitement ultérieur.
