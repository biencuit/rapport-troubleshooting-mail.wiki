
# Troubleshooting Mail

- Auteur(s) : S. Carlier
- Date : 14 janvier 2026
- Usage des IAGs : J'ai utilisé l’intelligence artificielle pour améliorer ma page wiki.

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
- Machine : client (directeur) depuis toto
- Interface : eth0

---

#### Analyse du trafic IMAP (consultation des emails)
- Filtre utilisé : `tcp.stream eq 0`

**Procédure :**
1. Lancement d’une capture réseau sur la machine cliente
2. Ouverture du client de messagerie `mutt`
3. Consultation de la boîte de réception
4. Arrêt de la capture après lecture des messages

**Résultat observé :**
- Des échanges réseau sont observés entre le client (192.168.0.10) et le serveur mail (192.168.0.5)
- Le trafic utilise le port TCP 143
- Le protocole identifié est IMAP

**Analyse :**
Cette capture montre que le client de messagerie communique correctement avec le serveur mail via le protocole IMAP.
La réception et la consultation des emails fonctionnent normalement, ce qui confirme que le service IMAP (Dovecot) est opérationnel.

<img width="1135" height="543" alt="image" src="https://github.com/user-attachments/assets/3d22dd25-9e50-4d4b-bca1-4df4b374a12a" />

---

#### Analyse du trafic SMTP (envoi des emails)
- Filtre utilisé : `tcp.port == 25`

**Procédure :**
1. Lancement d’une capture réseau sur la machine cliente
2. Tentative d’envoi d’un email depuis `mutt`
3. Arrêt de la capture après l’échec de l’envoi

**Résultat observé :**
- Une connexion TCP est établie entre le client (192.168.0.10) et le serveur mail (192.168.0.5) sur le port 25
- Le dialogue SMTP suivant est observé :
  - Établissement de la connexion TCP
  - Bannière SMTP : `220 mail.woodytoys.lab ESMTP Postfix`
  - Commande `HELO directeur.woodytoys.lab`
  - Commande `MAIL FROM:<toto@woodytoys.lab>` acceptée (`250 2.1.0 Ok`)
  - Commande `RCPT TO:<tutu@woodytoys.lab>` rejetée
- Le serveur répond par l’erreur :
  - `554 5.7.1 <tutu@woodytoys.lab>: Recipient address rejected`
- La connexion SMTP est ensuite fermée

**Analyse :**
La capture Wireshark montre que la connexion SMTP est correctement établie et que le dialogue débute normalement.
L’expéditeur est accepté par le serveur, ce qui confirme que le client est autorisé à relayer des emails.

Le refus intervient lors de la commande `RCPT TO`, indiquant que le serveur SMTP rejette explicitement le destinataire.
Le problème ne se situe donc ni au niveau du réseau ni de l’établissement de la session SMTP, mais lors de la validation du destinataire par le serveur mail.

<img width="1139" height="528" alt="image" src="https://github.com/user-attachments/assets/bd71c0e1-63c0-4bf2-9b11-d9de2b1bd539" />

### Outil : postconf
- Machine : serveur mail
- Commandes :
  - `postconf mydestination`
  - `postconf mynetworks`

**Output attendu :**
- Le réseau interne `192.168.0.0/24` doit apparaître dans la directive `mynetworks`
- Les clients du LAN doivent être reconnus comme autorisés à relayer

**Output obtenu :**
- `mydestination = $myhostname localhost.$mydomain localhost $mydomain`
- `mynetworks = 182.168.0.0/24 127.0.0.0/8 [::1]/128`

**Analyse :**
Une erreur de configuration est observée dans la directive `mynetworks`.  
Le réseau `182.168.0.0/24` est incorrect et ne correspond pas au réseau réel de l’infrastructure (`192.168.0.0/24`).

Les clients du réseau interne ne sont pas reconnus comme des hôtes de confiance par Postfix et ne sont pas autorisés à relayer des emails.  

<img width="818" height="579" alt="Capture d&#39;écran 2026-01-14 215822" src="https://github.com/user-attachments/assets/7b074b6d-1db4-4388-bd5e-17b3cb8d8f6a" />

## 3. Identification et description du problème

### 3.1 Hypothèse expliquant le bug

Lors des tentatives d’envoi d’emails avec le client de messagerie `mutt`, des erreurs SMTP de type  
`5.7.1 Recipient address rejected`.

Ces erreurs indiquent un refus du serveur SMTP lors de la validation de l’envoi.  
Les tests réseau (ping, telnet) et les vérifications de services montrent que le serveur mail est accessible et que le service SMTP est actif.

L’hypothèse formulée est que le serveur Postfix ne reconnaît pas les machines clientes comme appartenant au réseau interne autorisé à relayer des emails, en raison d’une erreur de configuration du réseau de confiance (`mynetworks`).

### 3.2 Vérification de la configuration réseau de confiance

Une vérification de la configuration Postfix a été effectuée sur le serveur mail à l’aide de la commande `postconf`.

**Commande utilisée :**
- `postconf mynetworks`

**Résultat obtenu :**
- `mynetworks = 182.168.0.0/24 127.0.0.0/8 [::1]/128`

**Analyse :**
Le réseau `182.168.0.0/24` configuré dans la directive `mynetworks` est incorrect et ne correspond pas au réseau réel de l’infrastructure (`192.168.0.0/24`).

En conséquence, les clients du réseau `192.168.0.0/24` ne sont pas considérés comme des hôtes de confiance par le serveur Postfix et ne sont pas autorisés à relayer des emails.

### 3.3 Impact de la configuration incorrecte sur le service SMTP

La directive `mynetworks` définit les hôtes autorisés à relayer des emails sans authentification SMTP.

En raison de l’erreur d’adressage observée dans cette directive, les machines clientes sont traitées comme des hôtes externes non autorisés.  
Le serveur SMTP applique alors des règles de restriction et rejette les messages lors de la phase de validation du destinataire.

Cette configuration explique les erreurs SMTP observées lors de l’envoi d’emails depuis les clients internes, malgré :
- une connectivité réseau fonctionnelle
- un service SMTP actif
- des adresses expéditeur et destinataire syntaxiquement correctes

Le problème est donc clairement identifié comme une erreur de configuration du réseau de confiance côté serveur mail.

## 4. Proposition de solution 
Le fichier /etc/postfix/main.cf a été corrigé. Ensuite, il faut relancer le postfix avec la commande postfix reload.
<img width="814" height="579" alt="image" src="https://github.com/user-attachments/assets/2be5f056-ac4c-4a58-a573-42f922a06318" />
<img width="811" height="579" alt="image" src="https://github.com/user-attachments/assets/235b4005-ed78-4d4a-949a-d66429801a4b" />

 Voici ce que cela donne sur Wireshark : 

<img width="643" height="591" alt="image" src="https://github.com/user-attachments/assets/babf91d0-0ca5-4fb3-994f-2d2fdd764168" />
