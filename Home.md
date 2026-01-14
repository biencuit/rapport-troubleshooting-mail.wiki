
# Troubleshooting Mail

- Auteur(s) : S. Carlier
- Date : 14 janvier 2026
- Usage des IAGs : Aucun

## 1. Bug Report

### Description du système

- Environnement : Simulation réseau sous GNS3
- Client mail : mutt
- Réseau :
  - Domaine : woodytoys.lab
  - Réseau : 192.168.0.0/24
  - Clients en DHCP
  - Serveur mail : 192.168.0.5

### Circonstances d’apparition du bug

1. L’utilisateur se connecte sur une machine cliente 
2. Il lance le client mail `mutt`
3. Il peut consulter et lire ses emails existants
4. Lorsqu’il tente d’envoyer un email, l’envoi échoue

### Bug observé

- Résultat attendu :  
  L’email est transmis au serveur SMTP.

- Résultat observé :  
  L’email ne peut pas être envoyé. L’utilisateur reste bloqué lors de l’envoi.

La réception des emails fonctionne correctement.

### Voici le schéma représentant l'infrastructure analysée, avec son adressage IP :
<img width="882" height="669" alt="Capture d&#39;écran 2026-01-14 182041" src="https://github.com/user-attachments/assets/c0b2d042-33bc-442b-9f8e-9caa358a0ee9" />

## 2. Collecte des symptômes

### Outil : ip a
- Machine : client (directeur)

**Output attendu :**
- Adresse IP attribuée par DHCP dans le réseau 192.168.0.0/24

**Output obtenu :**
- Adresse IP : 192.168.0.10/24

**Analyse :**
Le client dispose d’une configuration réseau valide.  
Le DHCP et l’adressage IP ne sont pas à l’origine du problème.

<img width="809" height="577" alt="Capture d&#39;écran 2026-01-14 183001" src="https://github.com/user-attachments/assets/cc8b0aaf-ba75-443c-b049-05e30ee8e76f" />

---

### Outil : ping
- Machine : client (directeur)
- Cible : 192.168.0.5 (serveur mail)

**Output attendu :**
- Réponses ICMP sans perte de paquets

**Output obtenu :**
- 16 paquets transmis, 16 reçus
- 0 % de perte

**Analyse :**
La connectivité réseau entre le client et le serveur mail est fonctionnelle.  
Le problème ne se situe pas au niveau du réseau IP.

<img width="815" height="585" alt="Capture d&#39;écran 2026-01-14 183148" src="https://github.com/user-attachments/assets/d397e98d-097d-4599-8728-a91b27325d7a" />

---
### Outil : telnet (SMTP)
- Machine : client (directeur)
- Cible : 192.168.0.5 (serveur mail)
- Port : 25 (SMTP)

**Output attendu :**
- Établissement d’une connexion TCP vers le serveur SMTP
- Réponse du service SMTP indiquant que le serveur est prêt

**Output obtenu :**
- Connexion établie avec succès
- Message de bienvenue du serveur :
  - `220 mail.woodytoys.lab ESMTP Postfix`

**Analyse :**
La connexion TCP vers le serveur mail sur le port 25 est fonctionnelle.  
Le service SMTP (Postfix) répond correctement aux connexions entrantes depuis le client.
Ce test confirme que le serveur SMTP est opérationnel.

<img width="814" height="174" alt="Capture d&#39;écran 2026-01-14 203034" src="https://github.com/user-attachments/assets/9f20a0b6-c903-4f6f-ae68-547035e38254" />


---

### Outil : netstat
- Machine : serveur mail
- Commande : `netstat -lntp | grep :25`

**Output attendu :**
- Service SMTP en écoute sur le port 25

**Output obtenu :**
- Le service SMTP (processus `master`) écoute sur `0.0.0.0:25` et `:::25`

**Analyse :**
Le service SMTP est actif et accessible sur toutes les interfaces réseau.
Le problème d’envoi d’emails ne provient pas d’un service arrêté ou d’un port bloqué.

<img width="814" height="575" alt="Capture d&#39;écran 2026-01-14 184223" src="https://github.com/user-attachments/assets/cf92fae0-7787-4434-989f-ed10cf18e3c2" />

---

### Outil : mutt / Wireshark
- Machine : client (directeur)
- Action : tentative d’envoi d’un email via `mutt`
- Outil d’analyse réseau : Wireshark (serveur mail)
- Filtre utilisé : `tcp.port == 25`

**Output attendu :**
- Lancement de l’éditeur de texte pour la rédaction du message
- Initiation d’une connexion SMTP vers le serveur mail
- Apparition de paquets SMTP dans Wireshark

**Output obtenu :**
- Message d’erreur lors du lancement de `mutt` :
  - `sh: 1: /usr/bin/editor: not found`
- Aucun paquet réseau observé sur le port 25 dans Wireshark

### Execution de la commande mutt : 
<img width="814" height="578" alt="Capture d&#39;écran 2026-01-14 191951" src="https://github.com/user-attachments/assets/d4a0784a-fc38-436a-aa85-f4a4ded448b3" />

### Cliquer sur m pour rédiger un mail : 
<img width="814" height="579" alt="Capture d&#39;écran 2026-01-14 191828" src="https://github.com/user-attachments/assets/ae88b53c-af83-4d22-8263-8f6fc54f3956" />

### Ecrire le destinataire : 
<img width="817" height="577" alt="Capture d&#39;écran 2026-01-14 191859" src="https://github.com/user-attachments/assets/701b4091-7a61-4c70-8362-539fdd08a52a" />

### Ecrire le sujet : 
<img width="814" height="577" alt="Capture d&#39;écran 2026-01-14 191913" src="https://github.com/user-attachments/assets/aeb42c44-dd3f-46f4-a341-44f8ff6ef62c" />

### Observation de la réponse : 
<img width="812" height="578" alt="Capture d&#39;écran 2026-01-14 191924" src="https://github.com/user-attachments/assets/e1a35d36-d4b9-48fc-ab02-6ea4c6c07935" /><br>

**Analyse :**
Le client de messagerie `mutt` ne parvient pas à lancer l’éditeur de texte nécessaire à la rédaction du message.
L’envoi de l’email est interrompu avant toute tentative de connexion SMTP.

<img width="1854" height="396" alt="Capture d&#39;écran 2026-01-14 191242" src="https://github.com/user-attachments/assets/8157c774-e772-47a9-a957-5d5432e8349c" />


## 3. Identification et description du problème 

Sur base de vos indices, vous devriez à présent arriver à comprendre le problème.  

1. Décrivez et expliquez, sur base d'une synthèse des indices récoltés et des conclusions que vous en avez tiré, une hypothèse expliquant le bug observé. Il doit y avoir un lien clair entre les indices et l'hypothèse.  


Exemple fictif et non technique :  
   * Mon "bug" est la disparition du chocolat de l'armoire à friandise alors qu'il y avait une tablette complète une heure plus tôt.   
   * J'investigue et récolte un indice : mon fils a du chocolat sur le visage
   * Hypothèse : mon fils a mangé le chocolat.  
Ici, le lien entre l'indice observé et l'hypothèse est assez évident. 


2. Votre hypothèse devrait vous indiquer une erreur probable dans les configurations.  Allez à présent vérifier dans les fichiers de configuration si elle est correcte.  

## 4. Proposition de solution 
Une fois le problème identifié, il faut le corriger.  

- Expliquez les changements effectués pour rétablir l'état attendu du système. 
- Validez votre résolution :
  * donnez les commandes à utiliser pour prouver que le bug est résolu. 
  * montrer une preuve (screenshot) que c'est bien le cas
