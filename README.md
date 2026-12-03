# Test PFE – ING-05 – Échange sécurisé des données de santé (HL7 FHIR)

**Candidat :** Mohamed Khalil KRIDANE
**Projet :** ING-05 – AmbuLink, année 2026-2027

> Toutes les données présentes dans ce dépôt sont fictives.

---

## 1. Le scénario que j'ai retenu

La question parle de « l'envoi du dossier d'un patient à une clinique ». Plutôt que de raisonner sur un échange générique entre deux hôpitaux, je me suis placé dans le cas qui me semble le plus proche d'AmbuLink : une équipe d'ambulance prend en charge un patient, saisit ses informations sur une tablette, puis les envoie à la clinique qui va le recevoir, si possible avant l'arrivée.

Ce contexte change pas mal de choses par rapport à un échange entre deux systèmes fixes :

- l'émetteur est un **appareil mobile**, qui sort des locaux et peut être perdu, volé ou partagé entre plusieurs équipes ;
- l'envoi se fait souvent **en urgence**, sur un réseau mobile ;
- la **clinique destinataire est choisie au dernier moment**, parfois à partir d'une indication du régulateur ;
- l'échange passe par une **API FHIR (REST / JSON)**, donc par toute une chaîne : tablette → réseau opérateur → proxy / load balancer → serveur FHIR → logiciel de la clinique.

## 2. Le socle que je considère comme acquis

Certaines protections sont indispensables, mais tellement attendues que je préfère les poser dès le départ plutôt que de les compter parmi mes 5 risques :

- chiffrement des échanges en **TLS 1.2 minimum** (1.3 de préférence) ;
- chiffrement des bases de données et des sauvegardes ;
- authentification **OAuth 2.0 / SMART on FHIR**, avec des droits (scopes) limités ;
- journalisation des accès avec des ressources FHIR **`AuditEvent`** ;
- respect du cadre légal tunisien : loi organique n° 2004-63 sur la protection des données personnelles, avec autorisation de l'**INPDP** pour le traitement de données de santé.

La question qui m'intéresse est donc : **qu'est-ce qui peut encore mal tourner une fois tout cela en place ?** Les 5 risques ci-dessous répondent à cette question.

## 3. Ma démarche

J'ai suivi le trajet de la donnée, de la tablette jusqu'à l'écran du soignant de la clinique. À chaque étape, je me suis posé les six questions du modèle **STRIDE** :

| Lettre | Menace | Question posée |
|---|---|---|
| S | Spoofing (usurpation) | Quelqu'un peut-il se faire passer pour un autre ? |
| T | Tampering (altération) | La donnée peut-elle être modifiée ou piégée ? |
| R | Repudiation (répudiation) | Peut-on nier avoir fait une action ? |
| I | Information disclosure (fuite) | La donnée peut-elle être vue par quelqu'un qui ne devrait pas ? |
| D | Denial of service | Le service peut-il être rendu indisponible ? |
| E | Elevation of privilege | Quelqu'un peut-il obtenir plus de droits que prévu ? |

J'ai ensuite gardé les 5 risques qui me paraissaient à la fois **réalistes dans le contexte d'une ambulance** et **non couverts par le socle** :

| # | Risque | Où ? | STRIDE |
|---|---|---|---|
| 1 | Le dossier part vers une fausse clinique | Envoi | S |
| 2 | Un jeton d'accès volé est réutilisé | Tablette / API | S, E |
| 3 | Une ressource FHIR piégée est reçue par la clinique | Réception / affichage | T, D |
| 4 | Des données de santé fuient dans les URL et les journaux | Infrastructure | I |
| 5 | La tablette de l'ambulance est volée ou compromise | Tablette | I, E |

Pour chaque risque, je donne : le scénario, pourquoi le socle ne suffit pas, comment je m'en protège, et comment je vérifierais que la protection fonctionne vraiment.

---

## 4. Les 5 risques

### Risque 1 – Le dossier part vers une fausse clinique

**Scénario.** Le régulateur indique à l'équipe vers quelle clinique se diriger. Si l'adresse du serveur FHIR de la clinique provient d'un élément modifiable (message, QR code, paramètre saisi à la main) ou si le DNS est empoisonné, la tablette peut envoyer le dossier complet à un serveur contrôlé par un attaquant.

**Pourquoi le socle ne suffit pas.** TLS chiffre la connexion, mais il ne dit pas *avec qui*. Un attaquant peut tout à fait obtenir un certificat parfaitement valide pour un domaine qui ressemble à celui de la clinique (`clinique-elamen-sfax.com` au lieu de `clinique-elamen.tn`). Le canal est chiffré… vers la mauvaise personne.

**Comment je m'en protège.**
- Les adresses des cliniques proviennent **uniquement d'un annuaire AmbuLink signé** (ressources FHIR `Organization` et `Endpoint`), géré par l'administration. Aucune adresse n'est saisie librement.
- **TLS mutuel (mTLS)** : chaque clinique présente un certificat émis par une autorité de certification privée AmbuLink. La tablette n'accepte que cette autorité (épinglage), et non les autorités publiques.
- Avant l'envoi, la tablette affiche le nom de la clinique tiré du certificat et l'ambulancier le confirme d'un geste.

**Comment je vérifie.** Je monte un serveur de test avec un certificat public valide mais non émis par l'autorité AmbuLink : la tablette doit refuser la connexion et ne rien envoyer.

---

### Risque 2 – Un jeton d'accès volé est réutilisé

**Scénario.** Avec OAuth « classique », la tablette reçoit un jeton de type *bearer* : quiconque le possède peut l'utiliser. Si ce jeton fuit (malware sur la tablette, journal de débogage, sauvegarde, partage de connexion douteux), l'attaquant peut lire ou écrire des dossiers depuis n'importe quelle machine jusqu'à l'expiration du jeton.

**Pourquoi le socle ne suffit pas.** OAuth est bien en place, mais un jeton bearer n'est lié à aucun appareil. L'authentification protège l'obtention du jeton, pas son usage ensuite.

**Comment je m'en protège.**
- **Jetons liés à l'appareil** (*sender-constrained tokens*), soit avec **DPoP** (RFC 9449), soit avec un certificat mTLS (RFC 8705). Sans la clé privée de la tablette, le jeton volé ne sert à rien.
- Cette clé privée est générée et conservée dans le **composant matériel sécurisé** de la tablette (Android Keystore / StrongBox) et ne peut pas être exportée.
- **Durée de vie courte** (quelques minutes) et **droits limités à la mission** : la tablette peut créer `Patient`, `Encounter` et `Observation` pour son intervention, mais pas parcourir l'ensemble des dossiers.
- Révocation immédiate des jetons si la tablette est déclarée perdue (voir risque 5).

**Comment je vérifie.** Je récupère un jeton valide sur une tablette de test, puis je l'utilise depuis un autre poste : le serveur doit répondre `401`.

---

### Risque 3 – Une ressource FHIR piégée est reçue par la clinique

**Scénario.** Une ressource FHIR peut contenir un résumé lisible en XHTML (le champ `text.div`), affiché tel quel par certains logiciels. Si un attaquant, ou une tablette compromise, y insère un `<script>` ou une balise `<img onerror=...>`, le code s'exécute dans le navigateur du soignant qui ouvre le dossier, avec sa session (XSS stockée). Autre variante : un `Bundle` énorme ou très imbriqué, envoyé pour saturer le serveur de la clinique.

**Pourquoi le socle ne suffit pas.** TLS et OAuth garantissent que l'expéditeur est authentifié, pas que ce qu'il envoie est sain. Un émetteur légitime peut lui-même avoir été compromis.

**Comment je m'en protège.**
- **Validation systématique** de chaque ressource reçue contre un profil FHIR défini par AmbuLink (champs autorisés, types, cardinalités). Ce qui n'est pas conforme est rejeté avant d'être enregistré.
- **Narratif `text.div`** : la spécification FHIR interdit déjà les scripts, les formulaires et les attributs d'événement dans ce champ. J'applique cette règle strictement, ou plus simplement je supprime le narratif reçu et je le régénère côté clinique à partir des données structurées.
- **Limites** sur la taille des requêtes, la profondeur du JSON et le nombre d'entrées par `Bundle`, plus des délais d'expiration.
- Côté affichage, une **Content-Security-Policy** qui interdit les scripts inline, en dernière ligne de défense.

**Comment je vérifie.** J'ajoute à l'intégration continue une série de ressources malformées ou malveillantes (fuzzing) envoyées au serveur : toutes doivent être rejetées, et aucune ne doit le faire planter.

---

### Risque 4 – Des données de santé fuient dans les URL et les journaux

**Scénario.** En FHIR REST, la façon la plus naturelle de chercher un patient est :

```
GET /Patient?family=Trabelsi&birthdate=1987-04-12
```

Ces paramètres se retrouvent dans les journaux du proxy, du load balancer, du serveur web, de l'outil de supervision… Or ces journaux sont rarement protégés comme la base de données, ils sont souvent conservés longtemps et consultés par des équipes techniques qui n'ont pas à voir des données de santé.

**Pourquoi le socle ne suffit pas.** TLS chiffre bien l'URL sur le réseau, mais chaque composant qui termine la connexion TLS la voit en clair et l'enregistre. C'est une fuite qui se produit *derrière* le chiffrement.

**Comment je m'en protège.**
- Les recherches se font en **`POST /Patient/_search`** (prévu par la spécification FHIR) : les paramètres passent dans le corps de la requête, qui n'est pas journalisé.
- **Aucun identifiant parlant dans les URL** : les ressources ont des identifiants techniques opaques (UUID), jamais le numéro de CIN ou le nom.
- **Masquage des données personnelles** dans les journaux (règles au niveau du proxy et de la bibliothèque de logs) et durée de conservation courte.
- **Minimisation** : la clinique ne reçoit que ce qui est utile à la prise en charge (voir le bonus ci-dessous).

**Comment je vérifie.** Après une campagne de tests en préproduction avec des patients fictifs connus, je cherche leurs noms, dates de naissance et CIN dans tous les journaux. Aucun ne doit apparaître.

---

### Risque 5 – La tablette de l'ambulance est volée ou compromise

**Scénario.** La tablette reste dans un véhicule, passe d'une équipe à l'autre, peut être oubliée sur le lieu d'une intervention. Elle contient des dossiers en cache (pour pouvoir travailler sans réseau) et surtout les clés qui permettent d'envoyer des données au nom d'AmbuLink.

**Pourquoi le socle ne suffit pas.** Le socle protège les serveurs et les échanges ; ici, c'est l'extrémité de la chaîne qui est physiquement entre les mains de quelqu'un d'autre.

**Comment je m'en protège.**
- **Chiffrement complet** de l'appareil et de la base locale, avec une clé conservée dans le keystore matériel.
- **Gestion par MDM** : code obligatoire, verrouillage automatique, installation d'applications limitée au catalogue, **effacement à distance**.
- **Purge automatique** : dès que la clinique accuse réception du dossier, les données du patient sont supprimées de la tablette, et dans tous les cas au bout d'un délai court.
- **Révocation** du certificat de l'appareil et de ses jetons depuis une console centrale (lien avec le risque 2).
- **Authentification de l'ambulancier** à chaque prise de service, pour qu'aucune session ne reste ouverte en permanence.

**Comment je vérifie.** Je simule une tablette perdue : je mesure le délai entre la déclaration et la révocation effective, et je vérifie qu'aucun dossier ne reste sur l'appareil après une purge.

---

## 5. Bonus – Exemple de ressource `Patient`

Le fichier [`fhir/patient.json`](fhir/patient.json) contient un patient fictif au format **HL7 FHIR R4**. Je l'ai construit en cohérence avec les risques ci-dessus :

- l'`id` est un **UUID opaque** (risque 4) ;
- le numéro de CIN (fictif) est dans le corps de la ressource, **jamais dans une URL** ;
- le narratif `text.div` est **minimal et sans script** (risque 3) ;
- je n'ai mis que ce qui sert à une prise en charge d'urgence : identité, date de naissance, sexe, **personne à prévenir** et **langues parlées** (arabe et français), utiles quand le patient arrive dans une clinique où personne ne le connaît ;
- j'ai volontairement laissé de côté ce qui ne sert pas à la clinique dans ce contexte (profession, situation familiale, etc.) : c'est le principe de **minimisation**.

Le fichier a été validé avec la bibliothèque Python `fhir.resources` (modèles R4B) :

```bash
pip install fhir.resources
python -c "import json; from fhir.resources.R4B.patient import Patient; Patient.model_validate(json.load(open('fhir/patient.json'))); print('OK')"
```

## 6. Limites et suite

Pour rester dans le format demandé, j'ai laissé de côté deux sujets que je traiterais en priorité ensuite :

- **la répudiation** : signer chaque envoi avec une ressource `Provenance`, pour pouvoir prouver qui a transmis quoi et quand, ce qui compte en cas de litige médical ;
- **la disponibilité en zone blanche** : mettre les envois dans une file d'attente chiffrée sur la tablette et les transmettre dès que le réseau revient, sans jamais basculer vers un canal non sécurisé (SMS, messagerie grand public).
