Avec le prélèvement SEPA Core, les créanciers peuvent encaisser des paiements en euros, aussi bien au niveau national que dans les autres États membres de la zone SEPA.

*Le prélèvement SEPA sur cette page se rapporte toujours au prélèvement SEPA Core.*

# Configuration Prélèvement SEPA
Pour configurer vos paiements par prélèvement SEPA, contactez le [support Crédit Agricole](Données-de-contact). Les paramètres spécifiques au mode de paiement Prélèvement SEPA disponibles sont listés ci-dessous.

## Identifiant créancier
Pour créer un mandat de prélèvement SEPA, un identifiant créancier est obligatoire et la configuration des champs demandant le nom et l’adresse du créancier sur le mandat est supportée.

Pour pouvoir proposer le prélèvement SEPA comme mode de paiement, vous devez demander un identifiant créancier. L’identifiant créancier est obligatoire pour toutes les transactions de prélèvement SEPA. Il permet aux consommateurs de gérer plus facilement leurs mandats avec les marchands. Le prélèvement SEPA supporte la configuration des champs demandant le nom et l’adresse du créancier sur le mandat.  

Pour obtenir l’identifiant créancier, les démarches à suivre varient selon les réglementations locales. Selon le pays d’origine, le marchand doit adresser une demande d’identifiant créancier auprès de l’autorité fiscale, locale ou auprès d’un autre organisme.  

En Allemagne, le marchand doit faire une demande d’identifiant créancier auprès de la Banque fédérale d’Allemagne. Pour en savoir plus sur la démarche à suivre pour demander un identifiant créancier, consultez ce site: [http://www.bundesbank.de](https://www.bundesbank.de/en/tasks/payment-systems/sepa/creditor-identifier).

En Autriche, le marchand doit faire une demande d’identifiant créancier auprès de la Banque nationale d’Autriche. Pour en savoir plus sur la démarche à suivre pour demander un identifiant créancier en Autriche, consultez ce site: [www.oenb.at](https://www.oenb.at/Statistik/Meldewesen/Meldebestimmungen/Stammdaten/Creditor-ID.html).

## Action de paiement
Deux actions de paiement différentes sont possibles avec le mode de paiement Prélèvement SEPA:

**1. Autorisation:** Les paiements des commandes ne sont pas capturés/facturés mais seulement autorisés par le consommateur, donc réservés uniquement. Pour les transactions de débit, vous devez confirmer/capturer le montant manuellement.
   * Cette action de paiement du mode de paiement Prélèvement SEPA déclenche le type de transaction **autorisation.**
   * **Autorisation** est possible via les prestataires de services de paiement de Crédit Agricole Bank ou Hobex (pour les marchands en Autriche, en Allemagne et aux Pays-Bas).

**2. Achat:** Les paiements des commandes sont capturés/facturés automatiquement.
   * Cette action de paiement du mode de paiement Prélèvement SEPA déclenche le type de transaction **débit.**

Pour les paiements par prélèvement SEPA, une notification de prélèvement SEPA dûment remplie est obligatoire. Par conséquent, les paiements par prélèvement SEPA affichent le statut **En attente** pendant au moins deux jours.

## Descripteur
Le descripteur est le texte décrivant une commande sur le relevé bancaire du consommateur émis par sa banque. Il fournit des informations sur le consommateur en reliant un achat dans votre boutique à un débit spécifique sur le compte du consommateur.  

* Si le descripteur est **Désactivé,** le numéro de référence de la transaction est indiqué sur le relevé bancaire.
* Si le descripteur est **Activé,** le texte du descripteur par défaut est composé des 9 premiers caractères du nom de la boutique et du numéro de commande.  
  * Pour modifier le descripteur, contactez le [support Crédit Agricole](Données-de-contact).
  * Longueur max. du descripteur: 100 caractères.

Activez cette option pour envoyer le descripteur à chaque demande/réponse.

## Code BIC activé
Activez cette option pour afficher un champ de saisie du code BIC du consommateur lors de la finalisation de la commande. *Ce champ doit être dans ce cas saisi par le consommateur.*

# Opérations de traitement ultérieur
Les opérations de traitement ultérieur, par exemple le remboursement, ne sont actuellement pas prises en charge par l’application Crédit Agricole Shopify. Utilisez le Portail Smartpaiement Chargement des données en cours pour effectuer les opérations de traitement ultérieur.
