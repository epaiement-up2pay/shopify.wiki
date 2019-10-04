L’application Pay by Bank de Mastercard facilite les virements bancaires mobiles. Les consommateurs peuvent effectuer
des paiements via l’application de leur banque sans avoir à saisir leurs données de paiement et mots de passe.  

L’application Pay by Bank n’est actuellement *disponible qu’au Royaume-Uni.* L’application Pay by Bank peut être utilisée avec l’application Pingit de Barclays et avec les autres banques qui seront affiliées.

# Configuration application Pay by Bank
Pour configurer vos paiements avec l’application Pay by Bank, contactez le [support Crédit Agricole](Données-de-contact). Les paramètres spécifiques au mode de paiement avec l’application Pay by Bank disponibles sont listés ci-dessous.  

## Action de paiement
Les transactions via l’application Pay by Bank n’autorisent que l’action de paiement **Achat,** et la transaction **débit** est déclenchée avec le mode de paiement via l’application Pay by Bank.

Les transactions réussies (par ex. les paiements de commandes) sont capturées/facturées automatiquement et ne doivent pas être confirmées manuellement.

## Descripteur

Le descripteur est le texte décrivant une commande sur le relevé bancaire du consommateur émis par sa banque. Il fournit des informations sur le consommateur en reliant un achat dans votre boutique à un débit spécifique sur le compte du consommateur.

* Si le descripteur est **Désactivé,** l’émetteur/acquéreur génère une entrée par défaut pour chaque achat.

* Si le descripteur est **Activé,** le texte du descripteur par défaut est composé des 9 premiers caractères du nom de la boutique et du numéro de commande. Pour modifier le descripteur, contactez le [support Crédit Agricole](Données-de-contact). Longueur max.: 64 caractères.

Activez cette option pour envoyer le descripteur à chaque demande/réponse.

## String retour du site marchand
Le **String retour du site marchand** (URL) redirige les consommateurs vers votre boutique à partir de leurs applications de services bancaires mobiles.

# Opérations de traitement ultérieur
Les opérations de traitement ultérieur, par exemple le remboursement, ne sont actuellement pas prises en charge par l’application Crédit Agricole Shopify. Utilisez le Portail Smartpaiement Chargement des données en cours pour effectuer les opérations de traitement ultérieur.
