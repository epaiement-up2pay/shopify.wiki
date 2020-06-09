WeChat Pay est un portefeuille de l’application de messagerie instantanée WeChat utilisée en Chine et permet aux consommateurs d’effectuer des paiements avec leur smartphone. Pour les paiements en ligne, WeChat Pay propose un code QR ou un paiement in-app, selon que les consommateurs effectuent leurs achats sur un ordinateur portable/de bureau ou via une application mobile.

# Configuration WeChat Pay
Pour configurer vos paiements WeChat Pay, contactez le [support Crédit Agricole](Données-de-contact). Les paramètres spécifiques au mode de paiement WeChat Pay disponibles sont listés ci-dessous.

## Action de paiement
Les transactions par WeChat Pay n’admettent que l’option **Achat** et le type de transaction **Débit** est déclenché avec le mode de paiement WeChat Pay.

Les transactions réussies (par ex. les paiements de commandes) sont capturées/facturées automatiquement et ne doivent pas être confirmées manuellement.  

## Descripteur
Le descripteur est le texte décrivant une commande sur le relevé bancaire du consommateur émis par sa banque. Il fournit des informations sur le consommateur en reliant un achat dans votre boutique à un débit spécifique sur le compte du consommateur.

* Si le descripteur est **Désactivé,** la banque du consommateur génère une entrée par défaut pour chaque achat.

* Si le descripteur est **Activé,** le texte du descripteur par défaut est composé des 9 premiers caractères du nom de la boutique et du numéro de commande.
    * Pour modifier le descripteur, contactez le [support Crédit Agricole](Données-de-contact).
    * Caractères autorisés : ``voyelles infléchies``, ``0-9``,``a-z``,``A-Z``, `` ``, ``+``, ``,``, ``-``, ``.``
    * Longueur max. : 35 caractères

Activez cette option pour envoyer le descripteur à chaque demande/réponse.

## Paramètres sous-marchand
Entrez votre **identifiant marchand** et votre **nom marchand** pour associer les paiements à votre compte (champs obligatoires).

# Opérations de traitement ultérieur
Les opérations de traitement ultérieur, par exemple le remboursement, ne sont actuellement pas prises en charge par l’application Crédit Agricole Shopify. Utilisez le Portail Smartpaiement Chargement des données en cours pour effectuer les opérations de traitement ultérieur.  
