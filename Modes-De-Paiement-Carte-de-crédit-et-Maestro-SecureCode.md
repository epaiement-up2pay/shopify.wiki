La carte de crédit est l’un des modes de paiement les plus fréquemment utilisés dans le monde. Elle permet au consommateur (détenteur de la carte) d’acheter des marchandises et services en utilisant une carte de crédit (virtuelle).

Maestro SecureCode est une carte de débit Mastercard qui est traitée comme un paiement par carte de crédit.

# Configuration Carte de crédit
Pour configurer vos paiements par carte de crédit, contactez le [support Crédit Agricole](Données-de-contact). Les paramètres spécifiques au mode de paiement Carte de crédit disponibles sont listés ci-dessous.

## Plafonds avec et sans 3-D Secure
En fonction de la valeur de la commande, vous devrez envisager de réduire les risques de non-paiement et simplifier le processus de paiement. Par conséquent, l’application permet de configurer des plafonds avec et sans 3-D Secure.

Les paramètres des valeurs plafond définies ici doivent correspondre aux valeurs plafond définies dans votre contrat acquéreur. Les paramètres du contrat d’acquisition ne peuvent pas être annulés par les paramètres de l’application.   

Les six exemples ci-après vous aident à définir les plafonds en fonction de la valeur de la <br/> commande : <br/>
[![3D_Secure_Limits](img/thumbs/Credit_Agricole_Creditcard_3D_Secure_new_700px.png)](img/Credit_Agricole_Creditcard_3D_Secure_new.png)

### Uniquement 3-D Secure

3-D Secure est exigé pour tous les paiements.
Dans ce cas de figure, les valeurs plafonds 3-D Secure définies ne sont pas prises en compte et tous les paiements sont traités avec 3-D Secure.

## Action de paiement
Deux actions de paiement différentes sont possibles avec le mode de paiement Carte de crédit :  

**1. Autorisation :** Les paiements des commandes ne sont pas capturés/facturés mais seulement autorisés par le consommateur, donc uniquement réservés. Pour les transactions de débit, vous devez confirmer/capturer le montant manuellement.
Cette action de paiement du mode de paiement Carte de crédit déclenche le type de transaction **autorisation.**

**2. Achat :** Définit l’action de paiement sur **Achat** pour facturer automatiquement les paiements des commandes. Cette action de paiement du mode de paiement Carte de crédit déclenche le type de transaction **Achat.**

## Descripteur
Le descripteur est le texte décrivant une commande sur le relevé bancaire du consommateur émis par sa compagnie de cartes de crédit. Il fournit des informations sur le consommateur en reliant un achat dans votre boutique à un débit spécifique sur le compte du consommateur.  

* Si le descripteur est **Désactivé,** l’émetteur/acquéreur génère une entrée par défaut pour chaque achat.

* Si le descripteur est **Activé,** le texte du descripteur par défaut est composé des 9 premiers caractères du nom de la boutique et du numéro de commande. Pour modifier le descripteur, contactez le [support Crédit Agricole](Données-de-contact).

  **Données et structure :**  
  * Le nom du marchand ainsi que son emplacement s’affichent généralement sur le relevé bancaire du titulaire de la carte (données statiques). Ces champs, ou du moins une partie, sont utilisés pour afficher les données dynamiques sur le relevé du titulaire de la carte.  
  Outre ces données statiques, vous pouvez ajouter des renseignements sur les transactions pour une référence plus précise de vos ventes. Vous pouvez utiliser par exemple un numéro de facture, un numéro de réservation ou un identifiant de transaction. Ces données vous (marchand) sont généralement transmises. Étant donné que le champ a une longueur fixe, plus le nom du marchand est long, plus le nombre de caractères prévu pour les données dynamiques est plus petit, p.ex. :

      * VISA : Désignation : 25 caractères, emplacement : 13 caractères  
      * Mastercard : Désignation : 22 caractères, emplacement : 13 caractères
      * JBC : Désignation : 25 caractères, emplacement : 13 caractères   

  * Il faut prendre en compte tous ces paramètres avant de définir un descripteur dynamique car le texte dépassant la longueur autorisée est coupé et supprimé.

  * Veuillez noter que des restrictions spécifiques s’appliquent en fonction des systèmes de cartes.

  * *Remarque : L’émetteur est libre de décider lesquelles des données fournies dans le descripteur dynamique sont imprimées sur le relevé du titulaire de la carte. Par conséquent, Crédit Agricole ne peut pas garantir que les données du descripteur dynamique sont entièrement imprimées sur le relevé du titulaire de la carte.*

  * La Crédit Agricole Bank reçoit les données de la transaction via la plateforme de traitement Crédit Agricole, cherche l’adresse du marchand, consolide les données d’adresse statiques et les données de vente dynamiques (qui incluent le nom et l’emplacement du marchand) et transmet à l’émetteur les données et la demande de paiement. La quantité de données qui apparaîtra plus tard sur le relevé du client peut varier d’un émetteur à un autre.

Activez cette option pour envoyer le descripteur à chaque demande/réponse.

## Indicateur de défi
Utilisez cette fonction pour définir votre préférence concernant la soumission ou non de chaque transaction par carte de crédit à une [authentification forte du client (SCA)](https://doc.wirecard.com/CreditCard_3DS2.html#CreditCard_PSD2_SCA).

> _La [**D**irective sur les **S**ervices de **P**aiement 2 (DSP2)](https://doc.wirecard.com/CreditCard_3DS2.html#CreditCard_PSD2) a pour but de réduire la fraude dans le secteur européen de l’e-commerce. Elle rend la SCA obligatoire pour les paiements en ligne initiés par le consommateur._

Options disponibles :

* **Pas de préférence** (par défaut).
* **Aucun défi demandé :** Sélectionnez cette option si vous ne voulez pas demander une SCA pour chaque transaction par carte de crédit. Si cette option est sélectionnée, il peut y avoir un taux de change plus élevé mais également une augmentation du risque de fraude.

  > _Aucun transfert de responsabilité n’a lieu._

* **Défi demandé :** Sélectionnez cette option pour demander une SCA pour chaque transaction par carte de crédit. Si cette option est sélectionnée, cela peut réduire la fraude mais également entraîner un taux de change plus faible.

# Opérations de traitement ultérieur
Les opérations de traitement ultérieur, par exemple le remboursement, ne sont actuellement pas prises en charge par l’application Crédit Agricole Shopify. Utilisez le Portail Smartpaiement Chargement des données en cours pour effectuer les opérations de traitement ultérieur.
