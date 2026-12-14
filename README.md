---
title: "EFS (Encrypting File System)"
description: "Comprendre le chiffrement hybride utilisé par EFS et le mettre en pratique sous Windows : chiffrement, partage de fichiers chiffrés, sauvegarde de certificats et agent de récupération."
show_toc: true
---

## 😎 Introduction

Les techniques cryptographiques font partie des éléments de base du fonctionnement d’une PKI (Public Key Infrastructure ou infrastructure de clé publique). Ce sont ces technologies qui seront concrètement utilisées pour fournir :

- La confidentialité, qui correspond au chiffrement des données de façon à ce qu’elles soient illisibles.
- L’authentification de l’utilisateur ou de l’ordinateur.
- L’intégrité des données qui assure que les données resteront non modifiées durant leur transit.

L’objectif de cette ressource est de fournir les bases essentielles qui te permettront de comprendre clairement le rôle de la cryptographie dans une infrastructure de PKI, et particulièrement son lien avec l’autorité de certification et les services/applicatifs utilisant des certificats.

La partie pratique sur la mise en place du système EFS (Encrypting File System) dans un environnement de groupe de travail (Workgroup), illustrera les techniques de chiffrement.

![](images/efs-introduction.png)

## 🎯 Objectifs

- ✅ Comprendre le fonctionnement du chiffrement hybride (symétrique/asymétrique) utilisé par EFS.
- ✅ Identifier les rôles des clés publiques, privées et des certificats dans un contexte de chiffrement de fichiers.
- ✅ Activer et utiliser le chiffrement EFS sur un poste Windows en Workgroup.
- ✅ Partager un fichier chiffré entre plusieurs utilisateurs sans compromettre la sécurité des clés privées.
- ✅ Sauvegarder et restaurer un certificat EFS pour garantir l'accès aux fichiers chiffrés.
- ✅ Mettre en place un agent de récupération EFS pour restaurer l'accès aux fichiers en cas de perte de clé utilisateur.
- ✅ Vérifier l’impact de la présence ou non d’un agent de récupération sur la récupération des fichiers chiffrés.

## 👉 Prérequis

Pour la partie pratique, tu as besoin de :

- Poste Windows 10 (Workgroup)
- Utilisateurs locaux : `user01`, `user02`, `user03`
- Accès administrateur local
- Dossier `C:\EfsTests` créé

---

## 🏁 C'est parti

### Retour sur le chiffrement des données (confidentialité)

Le chiffrement des données repose sur l’utilisation d’algorithmes mathématiques et des certificats.  
Deux types de chiffrement peuvent être utilisés, le chiffrement symétrique et le chiffrement asymétrique.

En introduction de ces technologies, regarde cette vidéo explicative :

[Voir la vidéo YouTube](https://www.youtube.com/watch?v=7W7WPMX7arI)

#### Le chiffrement symétrique

Le chiffrement symétrique utilise des algorithmes mathématiques (tels que DES, 3DES ou AES...) pour chiffrer les données.  
Étant donné que ces algorithmes mathématiques sont publiquement connus, un attaquant pourrait, en renversant l’algorithme, retrouver les données en clair.

C’est pour cela qu’un élément aléatoire doit être introduit dans le calcul mathématique, une valeur, généralement codée sur 128 ou 256 bits, qui permet de rendre le résultat aléatoire et donc très difficilement réversible.

Pour retrouver le texte en clair il faudrait essayer l’algorithme mathématique avec toutes les combinaisons possibles de clés aléatoires. Pour une clé codée sur 256 bits qui représente la norme actuelle, les temps de calcul seraient trop importants et humainement impraticables.

Cette clé, tirée aléatoirement avant chaque chiffrement, est appelée **clé symétrique**.

Le terme symétrique vient du fait que c’est la même clé qui, associée à l’algorithme mathématique, permet aussi bien le chiffrement que le déchiffrement des données.

#### Le chiffrement asymétrique

Dans le chiffrement asymétrique, deux clés sont utilisées (et non plus une seule comme dans le chiffrement symétrique) : la **clé publique** et la **clé privée**.

**Où sont stockées ces clés ?**

- La clé publique est liée au certificat, elle est incluse dans le certificat. En donnant mon certificat, je donne aussi ma clé publique.
- La clé privée, elle, est stockée à l’extérieur du certificat, dans un emplacement protégé.

La taille standard de clés privées/publiques est actuellement de 3072 ou 4096 bits.

**Qu’est-ce qu’un certificat ?**  
Un certificat est un fichier binaire qui contient (entre autres) :

- La clé publique !
- Des informations en clair sur le propriétaire des clés, leur durée de vie, les utilisations possibles...

Le point capital à comprendre ici est que, ces deux clés publique et privée, sont liées par un rapport mathématique de 1 à 1. Ce qui veut dire en clair que ce qui est chiffré avec l’une des deux clés ne peut être déchiffré que par l’autre clé correspondante.
{:.alert-info}

#### Comparatif chiffrement symétrique et asymétrique

> Quel est le plus couramment utilisé dans la pratique cryptographique ?

Effectuons une comparaison entre les deux types de chiffrement...

- Le chiffrement symétrique n’utilise qu’une seule clé pour chiffrer et déchiffrer. La clé étant de petite taille (256 bits par exemple), il est donc beaucoup plus rapide (100 fois ou plus) que le chiffrement asymétrique qui utilise deux clés de taille plus conséquente (3072 bits par exemple). L’inconvénient majeur du chiffrement symétrique est que les deux parties doivent déjà disposer d’un moyen sécurisé pour échanger la clé symétrique utilisée pour le chiffrement. De plus, avec quelques siècles, et en testant toutes les combinaisons de clés symétriques, il serait possible... théoriquement... de déchiffrer les données.
- Avec le chiffrement asymétrique, il n’est plus nécessaire de disposer de moyens sécurisés pour échanger la clé publique. Celle-ci peut être fournie sans aucune compromission de la sécurité ! Ce type de chiffrement est aussi 100 % sécurisé, étant donné qu’il n’y a aucun moyen mathématique de retrouver la valeur d’une clé privée à partir de la clé publique correspondante. L’inconvénient majeur du chiffrement asymétrique est la lenteur du chiffrement (deux clés de taille importante).

> On peut alors se reposer la question : quel est donc au final le type de chiffrement le plus utilisé ?

La réponse est paradoxale. En fait, dans la pratique, les deux technologies de chiffrement (symétrique et asymétrique) sont conjointement utilisées !

Le chiffrement symétrique étant plus rapide, il est utilisé pour chiffrer les données, alors que le chiffrement asymétrique, plus robuste lui, sera utilisé pour protéger la clé symétrique en la chiffrant en asymétrique.

---

## 🔐 EFS (Encrypting File System)

Avec le système **EFS (Encrypting File System)**, Microsoft propose une solution simple, efficace, totalement intégrée et gratuite pour le chiffrement des fichiers.

Ainsi, en cas de vol de l’ordinateur, la confidentialité des données sensibles reste préservée.

Le premier exemple d’utilisation de la cryptographie associée à des chiffrements et déchiffrements de fichiers (voir l'atelier de chiffrement EFS ci-après) nous permettra de comprendre clairement et par la pratique le fonctionnement des algorithmes de chiffrement et le rôle des certificats et clés privées/publiques associées.

### Fonctionnement

Le système de chiffrement de fichiers EFS (Encrypting File System) combine les systèmes de chiffrement **symétrique** et **asymétrique**.

Lorsque l’utilisateur demande à chiffrer un fichier, le système génère une clé symétrique aléatoire à l’aide de laquelle il chiffre le fichier (performance), cette clé est ensuite stockée dans un en-tête du fichier où elle est chiffrée en asymétrique à l’aide de la clé publique de l’utilisateur (sécurité maximale).

![](images/efs-chiffrement-cle-symetrique-en-tete.png)  
_Chiffrement du texte avec la clé symétrique, chiffrée elle-même dans un en-tête, avec la clé publique de l’utilisateur._

Lorsqu’un utilisateur demande à déchiffrer le fichier, le système accède à la clé privée de l’utilisateur, à l’aide de laquelle il déchiffre la clé symétrique qui est dans l’en-tête du fichier, le système déchiffre alors le fichier à l’aide de la clé symétrique.

![](images/efs-dechiffrement-cle-privee.png)  
_Déchiffrement de la clé symétrique à l’aide de la clé privée puis déchiffrement du texte avec la clé symétrique._

Pour pouvoir chiffrer des fichiers à l’aide du système EFS, l’utilisateur doit donc disposer d’un **certificat avec une clé publique et une clé privée**.  
Ce certificat peut être généré de façon automatique par le système (on parle de certificat autogénéré) lorsque l’ordinateur est en Workgroup.

Ce type de certificat peut être distribué plus simplement et plus sûrement par une **autorité de certification (CA)** lorsque l’ordinateur de l’utilisateur fait partie d’un domaine Active Directory (prochaine ressource sur l'Autorité de certification entreprise).

### Partage de fichiers chiffrés

Le chiffrement utilisant un certificat utilisateur est, de ce fait, plutôt lié à un usage strictement personnel.  
Microsoft introduit cependant la possibilité étonnante, pour un utilisateur, de pouvoir partager ses fichiers chiffrés.

Si l’on en voit clairement l’utilité (travail collaboratif par exemple sur le même fichier), on ne perçoit pas le mécanisme par lequel d’autres utilisateurs pourraient accéder aux fichiers chiffrés. **Il n’est bien sûr pas question de partager avec eux notre clé privée !**

> Mais alors comment c'est possible ?

Ici, la difficulté est de trouver une solution technique pour qu’un utilisateur puisse partager des fichiers chiffrés avec d’autres utilisateurs, sans pour autant leur donner accès à la clé privée de l’utilisateur qui partage le fichier.

Donner accès à cette clé privée complexifierait la procédure et surtout donnerait accès à... tous... les fichiers chiffrés par l’utilisateur qui aurait partagé sa clé privée. C’est donc inacceptable !

Une solution simple existe pourtant et c’est celle implémentée par Microsoft.

Voilà comment cela fonctionne : l’utilisateur qui a chiffré le fichier ne partage pas (jamais) sa clé privée. Ce n’est pas nécessaire !  
Pour déchiffrer le fichier, il suffit que les autres utilisateurs aient accès à la clé de chiffrement/déchiffrement symétrique.

Lorsque l’utilisateur qui a chiffré le fichier demande à le partager avec un autre utilisateur, le système duplique l’en-tête contenant la clé de chiffrement/déchiffrement symétrique pour créer un en-tête supplémentaire.

Ce nouvel en-tête est chiffré avec la clé publique de l’utilisateur avec lequel tu partages le fichier chiffré.

![](images/efs-partage-en-tete-u2.png)  
_L’utilisateur u2, avec lequel Bob a partagé son fichier, dispose de son en-tête contenant la clé symétrique qu’il chiffre avec sa clé publique (celle de l’utilisateur u2)._

Lorsque l’utilisateur, avec lequel tu as partagé ton fichier, souhaite le déchiffrer, il utilise sa clé privée pour déchiffrer la clé symétrique qui se trouve dans son en-tête, il utilise ensuite cette clé symétrique pour déchiffrer le document.

Et ainsi de suite pour chaque utilisateur avec lequel tu partages tes fichiers chiffrés...  
Ainsi, si tu partages ton fichier chiffré avec 10 utilisateurs, le fichier contiendra 11 en-têtes, le tien, plus 10 autres pour les utilisateurs avec qui tu partages le fichier chiffré, chaque en-tête étant protégé avec les clés privées/publiques de chaque utilisateur.

Chaque utilisateur n’accède donc qu’à son propre en-tête.

### Agent de récupération EFS

Un autre challenge intéressant serait de pouvoir disposer en interne d’un moyen de récupération de fichiers chiffrés.

Imagine par exemple qu’un employé quitte l’entreprise, ou pire qu’un événement grave l’empêche de reprendre son travail.

Comment l’entreprise peut-elle récupérer l’accès à ses fichiers chiffrés ?

Autoriser ce type de récupération est souvent souhaité et souhaitable en interne. Rappelle-toi que le système EFS est principalement conçu pour préserver la confidentialité de fichiers en externe (vol d’un portable lors d’un déplacement de collaborateurs par exemple).

La solution technique passe par la mise en place d’un ou de plusieurs **agents de récupération EFS**.

#### Fonctionnement

Ici, la difficulté est de trouver une solution technique pour qu’un utilisateur, qui sera l’agent de récupération EFS, puisse accéder à tous les fichiers chiffrés de tous les utilisateurs de l’entreprise, sans que ceux-ci lui aient communiqué leur clé privée.

Une solution simple existe là aussi et elle est très proche de celle utilisée pour le partage de fichiers chiffrés.

Voilà comment cela fonctionne :  
Lorsque l’utilisateur chiffre un fichier, si un agent de récupération est déclaré sur l’ordinateur de l’utilisateur, l’en-tête contenant la clé de chiffrement symétrique est automatiquement dupliqué et chiffré avec la clé publique de l’agent de récupération EFS.

Lorsque l’agent de récupération EFS souhaite accéder au fichier, il utilise sa clé privée pour déchiffrer l’en-tête contenant la clé de chiffrement symétrique, à l’aide de laquelle il déchiffre le contenu du document.

### Conclusion

Le système de chiffrement de fichiers EFS est simple et 100 % fiable. Son intégration au noyau NTFS lui garantit rapidité et performance.

Il peut protéger la confidentialité des données d’un utilisateur en externe, mais également si nécessaire en interne (si aucun agent de récupération n’est implémenté).

Afin de simplifier la gestion de fichiers chiffrés côté utilisateur, il est recommandé de modifier le registre afin de disposer d’un menu contextuel simplifiant le chiffrement et le déchiffrement de fichiers (voir pratique ci-après).

Il est également possible de créer un dossier chiffré à cet usage. L’utilisateur n’aura alors plus qu’à copier ou créer ses fichiers confidentiels dans ce dossier pour qu’ils soient automatiquement chiffrés.

En Workgroup, les certificats délivrés pour le système EFS sont dits "auto-signés", ce qui signifie qu’ils ne sont pas délivrés par une autorité de certification.  
Il faudra veiller à bien associer ce système à une authentification forte (authentification par carte à puce ou empreinte digitale par exemple) afin d’éviter qu’un attaquant qui aurait compromis le mot de passe de l’utilisateur puisse se connecter avec son compte et ainsi avoir accès aux données confidentielles.

---

## 💻 Partie pratique

Au-delà de l’implémentation du chiffrement EFS sur un ordinateur local, cet atelier te permettra d’appréhender de façon concrète les fondements de la cryptographie et les concepts associés (chiffrements symétrique et asymétrique, utilisation de clés privées et publiques).

Cette partie met aussi en pratique la gestion des certificats et de leurs formats.

### Prérequis

Comme mentionné précédemment, voici les prérequis pour cette partie pratique :

- Un ordinateur virtuel Windows 10 ou 11 en workgroup
- 3 utilisateurs :
  - User01
  - User02
  - User03
- Administrateur local activé, disposant d'un mot de passe
- Dossier à la racine de `C:` nommé `EfsTests`
- Les autorisations NTFS du dossier : Contrôle total à tout le monde

### Création de la console MMC

Crée une console MMC (Microsoft Management Console) personnalisée pour visualiser les certificats de l’administrateur local.

Utilise le compte Administrateur local pour la procédure suivante :

✨ Fais un clic droit sur l’**icône Windows** et sélectionne le menu **Exécuter**, saisis **mmc** puis clique sur le bouton **OK**.

✨ Dans la console **Contrôle de compte d’utilisateur**, clique sur le bouton **Oui** pour autoriser l’exécution de la console (il est possible que cette fenêtre ne s’affiche pas, ce n’est pas important pour la suite de la ressource).

✨ Sélectionne le menu **Fichier\Ajouter\Supprimer un composant logiciel enfichable**

✨ Dans la fenêtre **Ajouter ou supprimer des composants logiciels enfichables**, dans la zone **Composants logiciels enfichables disponibles** sélectionne **Certificats**, clique sur le bouton **Ajouter**, sélectionne **Mon compte d’utilisateur** et clique sur le bouton **Terminer**.

✨ Sélectionne à nouveau le composant enfichable **Certificats**, **clique** sur le bouton **Ajouter**, sélectionne **Un compte d’ordinateur** puis clique sur les boutons **Suivant**, **Terminer** et **OK**.

✨ Développe **Certificats\Utilisateur actuel\Personnel**. Ce dossier contient les certificats personnels de l’utilisateur Administrateur. Il est actuellement vide.

✨ Ferme et enregistre cette console MMC personnalisée sur le bureau sous le nom **Certificats AdminW10**.

![](images/console-mmc-certificats-admin.png)

Les administrateurs locaux peuvent visualiser leurs certificats personnels mais également ceux de l’ordinateur local !

### Création du fichier/console MMC pour les utilisateurs

Crée un fichier et une console MMC personnalisée pour les utilisateurs **user01**, **user02** et **user03**.

✨ Déconnecte-toi de la session Administrateur local

✨ Connecte-toi avec l’utilisateur local **user01**

✨ Crée un nouveau document texte nommé **user01** dans le dossier `C:\EfsTests`

✨ Ouvre le fichier user01, ajoute-lui un contenu et enregistre-le

![](images/fichier-texte-user01.png)

✨ Crée et enregistre une **console MMC** affichant les certificats utilisateur sur le bureau en reproduisant la procédure précédente concernant l’administrateur local

![](images/console-mmc-certificats-user01.png)

✨ Reproduis la même chose pour les utilisateurs **user02** et **user03**.

Un utilisateur non administrateur ne peut pas ajouter le composant enfichable Certificats pour le compte de l’ordinateur.

![](images/console-mmc-utilisateur-1.png)
![](images/console-mmc-utilisateur-2.png)
![](images/console-mmc-utilisateur-3.png)

### Chiffrement des fichiers

#### Chiffrer le fichier de l’utilisateur user01

✨ Fais un clic droit sur le fichier **user01** et sélectionne le menu **Propriétés** puis clique sur le bouton **Avancé**.

✨ Coche **Chiffrer le contenu pour sécuriser les données** puis clique sur le bouton **OK** et à nouveau sur le bouton **OK**

![](images/chiffrer-contenu-attributs-avances.png)

✨ Dans la boîte de dialogue **Avertissement de chiffrement**, coche **Chiffrer le fichier uniquement** puis coche **Toujours chiffrer les fichiers uniquement.**

![](images/avertissement-chiffrement.png)

✨ Clique sur le bouton **OK** et à nouveau sur le bouton **OK**.

![](images/validation-chiffrement-ok.png)

Un message apparaît t'invitant à sauvegarder ton certificat.  
Ignore ce message pour le moment, nous reviendrons sur la sauvegarde des certificats plus tard.

![](images/fichier-chiffre-cadenas.png)

Le fichier de l’utilisateur est maintenant chiffré.  
L’activation du chiffrement est indiquée par l’ajout d’une icône représentant un cadenas fermé dans le coin supérieur droit du fichier.

Dans les versions précédentes de Windows (avant Windows 10), les fichiers chiffrés sont affichés en couleur verte.

#### Création d’un certificat autosigné

Nous allons vérifier qu’après chiffrement du fichier, le système EFS a généré automatiquement un **certificat autosigné** pour l’utilisateur.

✨ Ouvre la console MMC personnalisée **Certificats user01**  
✨ Développe **Certificats\Utilisateur actuel\Personnel**  
✨ Un nouveau certificat apparaît maintenant dans le dossier personnel de l’utilisateur **user01** !  
✨ Double-clique sur le certificat pour afficher ses propriétés  
✨ Sélectionne l’onglet **Général** et valide la durée de vie du certificat, à qui et par qui il a été délivré, ainsi que le lien avec une clé privée

![](images/certificat-autosigne-general.png)

Les propriétés du certificat affichent des informations en clair.  
Ici, le délivrement du certificat à user01 par user01 (certificat autosigné), les dates de validité (100 ans) et la liaison de ce certificat avec une clé privée.

✨ Sélectionne l’onglet **Détails** puis le champ **Clé publique**, la clé publique associée au certificat est affichée.

![](images/certificat-details-cle-publique.png)

✨ Sélectionne l’onglet **Chemin d’accès de certification**, il n’y a pas de mention d’autorité de certification. Seul apparaît le nom de l’utilisateur (c’est un certificat autosigné).

![](images/certificat-chemin-certification.png)

✨ Valide la possibilité de lire et de modifier le fichier **user01.txt**

✨ Ferme la session de l’utilisateur local **user01** et connecte-toi avec l’utilisateur local **user02**

✨ Essaye de lire le fichier chiffré **user01.txt** de l’utilisateur **user01**

✨ L’application Bloc-notes s’ouvre mais un message d’erreur "Accès refusé" s’affiche.

![](images/acces-refuse-user02.png)

L’utilisateur user02 ne dispose pas de la clé privée de user01 et ne peut donc pas déchiffrer la clé de chiffrement symétrique qui est dans l’en-tête du fichier.

✨ Ferme la session de l’utilisateur local **user02** et connecte-toi avec l’utilisateur local **Administrateur**

✨ Essaye de lire le fichier chiffré **user01.txt** de l’utilisateur **user01**. L’application Bloc-notes s’ouvre mais un message d’erreur "Accès refusé" s’affiche. L’administrateur local ne dispose pas de la clé privée de **user01** et ne peut donc pas déchiffrer la clé de chiffrement symétrique qui est dans l’en-tête du fichier.

![](images/acces-refuse-administrateur.png)

Disposer d’un compte administrateur ne donne pas accès aux fichiers chiffrés des utilisateurs !
{:.alert-info}

---

### Partage de fichiers chiffrés

> L’utilisateur local user01 souhaite partager son fichier chiffré avec l'utilisateur local user02.

Il est nécessaire que l'utilisateur **User02** dispose d'un certificat. Donc pour faire simple, il suffit qu'il chiffre un fichier, la génération d'un certificat autosigné pour l'utilisateur en question sera alors automatique.

#### Chiffrer un fichier de l’utilisateur user02

Il s'agit ici de reproduire la procédure précédente de chiffrement de fichier...

✨ Connecte-toi en tant que **user02**

✨ Fais un clic droit sur le fichier de **user02** et sélectionne le menu **Propriétés** puis clique sur le bouton **Avancé**

✨ Coche **Chiffrer le contenu pour sécuriser les données** puis clique sur le bouton **OK** et à nouveau sur le bouton **OK**

✨ Dans la boîte de dialogue **Avertissement de chiffrement**, coche **Chiffrer le fichier uniquement** puis coche **Toujours chiffrer les fichiers uniquement**

✨ Clique sur le bouton **OK** et à nouveau sur le bouton **OK**.

Comme précédemment, pas besoin de sauvegarder le certificat.

#### Partage du fichier chiffré de user01 avec user02

Connecte-toi avec l’utilisateur **user01**, essayons de partager son fichier chiffré avec les utilisateurs **user02** et **user03**.

✨ Fais un clic droit sur le fichier **user01.txt** et sélectionne le menu **Propriétés** puis clique sur le bouton **Avancé** puis clique sur le bouton **Détails**

✨ Dans la boîte de dialogue **Accès utilisateur à user01**, clique sur **Ajouter** puis clique sur le lien **Autre choix**

✨ Sélectionne le certificat de l’utilisateur **user02** et clique sur le bouton **OK**

✨ Clique trois fois sur les boutons **OK** pour valider toutes les boîtes de dialogue

![](images/partage-acces-utilisateur-user01.png)
![](images/partage-selection-certificat-user02.png)

L’utilisateur user03 n’ayant pas encore chiffré de fichier ne dispose pas encore d’un certificat EFS.  
Sans ce certificat, le système ne dispose pas d’une clé publique associée à l’utilisateur user03 qui lui permettrait de chiffrer son en-tête symétrique du chiffrement.

---

### Sauvegarde de certificats

***Objectif*** : sauvegarder et restaurer les certificats d’un utilisateur. Comprendre les différents formats de fichiers de certificats.

✨ Connecte-toi avec l’utilisateur local **user01**

✨ Clique sur l’icône **Afficher les icônes cachées** à gauche de la zone de notification dans la barre de tâches puis clique sur l’icône **Système de fichiers chiffrés - Sauvegardez votre clé de chiffrement des fichiers**.

![](images/icone-sauvegarde-cle-efs.png)

Cette icône n’est plus disponible au bout d’un certain nombre de connexions. Dans ce cas, saute cette étape et reprends à l’étape suivante "Sauvegarde par la console MMC personnalisée".
{:.alert-info}

✨ Dans la boîte de dialogue **Système de fichiers EFS (Encrypting File System)**, clique sur le menu **Sauvegarder maintenant (recommandé)**.

![](images/sauvegarder-maintenant.png)

✨ Dans la boîte de dialogue **Assistant exportation du certificat**, clique sur le bouton **Suivant**.  
Le seul format de fichier proposé ici est le format [PKCS #12](https://fr.wikipedia.org/wiki/PKCS12) (`.pfx`).  
Ce format de fichier inclut le certificat (qui inclut lui-même la clé publique) ainsi que la clé privée associée.

![](images/assistant-exportation-pfx.png)

✨ Clique sur Annuler pour quitter l’assistant. Nous allons relancer une sauvegarde des certificats mais avec une version de l’assistant plus complète.

### Sauvegarde par la console MMC personnalisée

✨ Ouvre la console MMC personnalisée **Certificats user01** créée sur le bureau de l’utilisateur  
✨ Développe **Certificats\Utilisateur actuel\Personnel\Certificats**  
✨ Fais un clic droit sur le certificat, sélectionne le menu **Toutes les tâches** puis le menu **Exporter**  
✨ La boîte de dialogue Assistant exportation du certificat s’ouvre, clique sur le bouton **Suivant**

![](images/mmc-exporter-certificat.png)

Lancer la sauvegarde depuis la console MMC personnalisée offre plus de choix que par l’assistant de sauvegarde de la barre de tâches.

✨ Sélectionne **Non**, ne pas exporter la clé privée puis clique sur le bouton **Suivant**.

![](images/export-sans-cle-privee.png)

✨ Les trois formats proposés ici ne sauvegarderont que le certificat et sa clé publique (sans la clé privée associée).

![](images/formats-export-sans-cle-privee.png)

Les formats en encodage DER ou base 64 (.cer) n’incluent que le certificat et sa clé publique.  
Le format PKCS #7 (.P7B) peut inclure également les certificats du chemin d’accès de certification (les certificats des autorités de certification qui ont délivré ce certificat).

✨ Clique sur **Annuler** pour annuler l’assistant et exécute-le à nouveau.

✨ La boîte de dialogue **Assistant exportation du certificat** s’ouvre, clique sur le bouton **Suivant**

✨ Sélectionne **Oui, exporter la clé privée** puis clique sur le bouton **Suivant**

![](images/export-avec-cle-privee.png)

Le format proposé ici PKCS #12 (.PFX) permet une sauvegarde aussi bien du certificat (avec sa clé publique intégrée) que de la clé privée associée.

On peut également choisir d’inclure les certificats du chemin de certification (les certificats des autorités de certification qui ont délivré ce certificat), demander la suppression de la clé privée après exportation, exporter toutes les propriétés étendues du certificat ou activer la confidentialité du certificat.

✨ Coche la case **Mot de passe** et saisis deux fois un mot de passe personnalisé dans les zones **Mot de passe** et **Confirmer le mot de passe** puis clique sur le bouton **Suivant**

![](images/export-mot-de-passe.png)

Il est également possible de protéger un fichier de sauvegarde de certificat en cochant l’option Noms de groupes et d’utilisateurs (recommandé) pour n’autoriser la restauration qu’au(x) groupe(s) ou utilisateur(s) indiqué(s).  
Cette option requiert cependant une intégration de l’ordinateur à un domaine Active Directory.

✨ Clique sur le bouton **Parcourir**, sélectionne l’emplacement **Bureau**, saisis **CertificatEfsUser01** dans la zone **Nom de fichier**, clique sur le bouton **Enregistrer** puis sur le bouton **Suivant** et sur le bouton **Terminer**.

---

### Supprimer le certificat EFS

✨ Dans la console **MMC**, fais un clic droit sur le certificat et sélectionne le menu **Supprimer**

✨ Clique sur le bouton **Oui** sur le message indiquant "vous ne pourrez plus lire les données chiffrées à l’aide de ce certificat. Voulez-vous supprimer ce certificat ?"

![](images/suppression-certificat-efs.png)

✨ Ferme la console MMC personnalisée **Certificats user01**.

✨ Valide que tu ne peux plus lire le fichier chiffré. Si tu peux toujours le lire, redémarre l’ordinateur.

---

### Restaurer un certificat

✨ Double-clique sur le fichier (.PFX) sauvegardé sur le bureau

✨ Dans la boîte de dialogue **Assistant importation du certificat**, sélectionne **Utilisateur actuel** puis clique sur le bouton **Suivant**

✨ Dans la zone **Nom du fichier**, valide le chemin d’accès au fichier `.pfx` puis clique sur le bouton **Suivant**

✨ Dans la zone **Mot de passe**, saisis le mot de passe utilisé lors de la sauvegarde du certificat

✨ Coche les options **Marquer cette clé comme exportable** et **Inclure toutes les propriétés étendues** puis clique sur le bouton **Suivant**

![](images/import-cle-exportable.png)

N’oublie pas de cocher Marquer cette clé comme exportable. Cela te permettra de sauvegarder et de transporter tes clés ultérieurement sinon le certificat importé ne pourrait plus être à nouveau exporté avec sa clé privée !
{:.alert-warning}

✨ Dans la boîte de dialogue **Magasin de certificats**, sélectionne **Sélectionnez automatiquement le magasin de certificats en fonction du type de certificat**, puis clique sur le bouton **Suivant** et sur le bouton **Terminer**.

✨ Un message indique que l’importation a réussi. Clique sur le bouton OK pour fermer le message

✨ Valide que le certificat EFS de l’utilisateur **user01** est à nouveau disponible dans sa console **MMC** personnalisée **Certificats user01**.

✨ Valide que l’utilisateur peut à nouveau lire le contenu de son fichier texte chiffré.

---

### Agent de récupération EFS

***Objectif*** : implémenter le compte utilisateur Administrateur en tant **qu’agent de récupération EFS local** et tester la récupération de fichiers chiffrés.

La méthodologie suivante est appliquée :

- Génération des certificats de l’agent de récupération EFS local
- Déclaration de l’agent de récupération sur l’ordinateur local
- Récupération des fichiers chiffrés des utilisateurs

✨ Connecte-toi avec l’utilisateur local **Administrateur**

✨ Crée un nouveau dossier `CertifsAR` sous le disque local `C:`. Ce nouveau dossier hébergera les certificats de l’agent de récupération EFS local.

#### Créer les certificats pour le rôle d’agent de récupération

✨ Ouvre une invite PowerShell en tant qu’administrateur et exécute la commande :

```powershell
cipher /r:c:\certifsAR\certificatAr
```

✨ Saisis deux fois un mot de passe choisi

![](images/cipher-creation-certificats-agent.png)

✨ Un certificat `certificatAr.cer` et un certificat `certificatAr.pfx` sont créés dans le dossier `C:\CertifsAR` :

![](images/certificats-agent-cer-pfx.png)

> **Question** : Pourquoi l’utilitaire cipher.exe a-t-il généré deux certificats ?  
> **Réponse** :
>
> - Le certificat au format DER (.cer) sera déployé sur les ordinateurs pour indiquer la présence d’un agent de récupération. Pour ce rôle, seule la clé publique de l’agent de récupération est nécessaire. Cette clé publique chiffrera la clé de chiffrement symétrique, réservée à l’agent de récupération.
> - Le certificat en format PKCS #12 (.PFX) ne sera utile que dans un contexte de récupération de fichiers chiffrés. Lui seul contient la clé privée qui permettra de déchiffrer la clé symétrique de chiffrement du fichier.

#### Déclarer un agent de récupération EFS sur l’ordinateur

La déclaration d’un agent de récupération EFS sur un ordinateur consiste simplement à déployer le certificat (.cer) de l’agent de récupération sur l’ordinateur. Cette tâche est effectuée au moyen d’une stratégie de groupe.

✨ Connecte-toi en tant qu’**Administrateur**. Ouvre une invite **PowerShell** en tant qu’administrateur et exécute la commande :

```powershell
Gpedit.msc
```

✨ La console de gestion **Éditeur de stratégie de groupe locale** s’ouvre.

✨ Développe l’arborescence **Configuration ordinateur\Paramètres Windows\Paramètres de sécurité\Stratégies de clé publique**

✨ Fais un clic droit sur **Système de fichiers EFS (Encrypting File System)** puis sélectionne le menu **Ajouter un agent de récupération de données**.

![](images/gpedit-ajouter-agent-recuperation.png)

✨ Dans la boîte de dialogue **Assistant ajout d’un agent de récupération**, clique sur le bouton **Suivant**.

✨ Dans la boîte de dialogue **Sélectionner des agents de récupération**, clique sur le bouton **Parcourir les dossiers** et sélectionne le fichier `C:\certifsAR\certificatAR.cer`.

L’assistant sélectionne intelligemment le fichier au format DER (.cer) qui ne contient que la clé publique de l’agent de récupération EFS. Déployer sur l’ordinateur un certificat contenant la clé privée de l’agent de récupération EFS compromettrait fortement la sécurité !
{:.alert-info}

✨ Clique sur le bouton **Oui** sur le message indiquant que Windows n’a pas pu déterminer si ce certificat a été révoqué. La détermination de révocation de certificats n’est possible que dans un contexte domaine et avec une autorité de certification entreprise. Ce sujet sera abordé dans d’autres ressources.

✨ Clique sur le bouton **Suivant** puis sur le bouton **Terminer**. Le certificat d’agent de récupération EFS (administrateur) apparaît maintenant dans la stratégie de groupe locale.

✨ Ferme la console de gestion Éditeur de stratégie de groupe locale.

![](images/agent-recuperation-strategie-locale.png)

#### Récupération de fichiers chiffrés

✨ Connecte-toi avec l’utilisateur local **user01**.

✨ Crée un nouveau fichier texte `user01V2` dans le dossier `C:\EfsTests` (avec un contenu) puis chiffre ce nouveau fichier.

✨ Fais un clic droit sur le fichier `user01V2` et sélectionne le menu **Propriétés** puis clique sur le bouton **Avancé** puis clique sur le bouton **Détails**.

✨ Valide que la zone **Certificats de récupération pour ce fichier tels que définis par la stratégie de récupération** affiche le certificat de l’agent de récupération EFS (administrateur).

![](images/certificat-recuperation-fichier.png)

> Prends soin de ne modifier aucun autre fichier. Cela modifierait les résultats de notre atelier.

✨ Connecte-toi en tant qu'administrateur. Essaye d’accéder aux fichiers chiffrés par les utilisateurs **user01**, **user02** et **user03**.

> **Question** : Peut-on déchiffrer les fichiers chiffrés par les utilisateurs ? Pourquoi ?
>
> **Réponse** : Non. On ne peut, pour le moment, déchiffrer aucun fichier chiffré d’aucun utilisateur, car l’agent de récupération ne dispose pas de certificat incluant sa clé privée sur cet ordinateur.  
> Ce certificat est bien disponible sous forme de fichiers, mais n’a pas encore été installé sur cet ordinateur !

✨ Ouvre la console **Certificats AdminW10** qui se trouve sur le bureau de l’administrateur. Développe **Certificats\Utilisateur actuel\Personnel**. Aucun certificat n’est disponible pour le moment pour la récupération EFS.

![](images/console-admin-aucun-certificat.png)

#### Installer la clé privée de l’agent de récupération EFS

✨ Double-clique sur le fichier `C:\certifsAR\CertificatAR.pfx`. L’icône des fichiers `PKCS #12 (.pfx)` inclut une clé privée. L’assistant d’importation du certificat s’affiche.

✨ Dans la boîte de dialogue **Assistant importation du certificat**, sélectionne **Utilisateur actuel** puis clique sur le bouton **Suivant**.

✨ Dans la zone **Nom du fichier**, valide le chemin d’accès au fichier `.pfx` puis clique sur le bouton **Suivant**.

✨ Dans la zone **Mot de passe**, saisis le mot de passe utilisé lors de la génération du certificat avec l’utilitaire **cipher.exe**.

✨ Coche les options **Marquer cette clé comme exportable** et **Inclure toutes les propriétés étendues** puis clique sur le bouton **Suivant**.

✨ Dans la boîte de dialogue **Magasin de certificats**, sélectionne **Sélectionnez automatiquement le magasin de certificats en fonction du type de certificat** puis clique sur le bouton **Suivant** et sur le bouton **Terminer**.

✨ Un message indique que l’importation a réussi. Clique sur le bouton **OK** pour fermer le message.

✨ Actualise la console **Certificats AdminW10** pour valider qu’un certificat d’agent de récupération EFS est maintenant correctement installé.

![](images/certificat-agent-recuperation-installe.png)

Le certificat installé inclut la clé privée, la colonne Rôles prévus indique qu’il s’agit d’un certificat de type Récupération de fichiers !

> **Question** : L’agent de récupération EFS peut-il lire les fichiers chiffrés des utilisateurs ?
>
> **Réponse** : Oui, mais uniquement pour les fichiers qui ont été créés après l’installation d’un agent de récupération. Donc uniquement pour le fichier texte user01V2.
>
> Les fichiers texte qui ont été créés avant l’installation de l’agent de récupération ne disposent pas de l’en-tête de l’agent de récupération, ils ne peuvent donc pas être déchiffrés !

#### Actualisation des en-têtes de l’agent de récupération

✨ Connecte-toi avec l’utilisateur local **user01**.

✨ Ouvre et referme (sans aucune modification) le fichier texte **user01**. Cette opération met à jour l’en-tête de l’agent de récupération pour ce fichier.

✨ Connecte-toi avec le compte **administrateur**.

✨ Valide la possibilité de lire le fichier texte chiffré de l’utilisateur **user01**.

✨ Procède de même avec les utilisateurs **user02** et **user03** pour actualiser l’en-tête de l’agent de récupération sur leurs fichiers respectifs.

✨ Connecte-toi à nouveau avec le compte **administrateur**.

✨ Valide la possibilité de lire les fichiers texte chiffrés des utilisateurs **user02** et **user03**.
