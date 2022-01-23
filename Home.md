# Chatbot Externe

Cliquez [ici](https://github.com/CardinPatson/noyau_devII_2TM2/blob/master/CDC/Cahier_des_charges_2TM2-2.pdf) pour visualiser le cahier des charges du module chatbot externe pour l'application de communication EPHECOM

## Analyse de l'organisation du projet

Tout d'abord, nous avons instauré une séance hebdomadaire de façon à rester à jour, séance organisée de telle sorte à ce que tout le monde puisse y assister.
Au fur et à mesure de l'avancement du projet, nous avons rajouté quelques séances afin de pouvoir terminer dans les temps.

Au début, nous travaillions tous ensemble et ensuite, nous nous sommes répartis le travail que nous mettions en commun à la séance suivante. Par exemple, le mvp, le cahier des charges et l'UML ont été réalisés de façon collective mais les différents modules ont été réalisés individuellement et regroupés après coup.
Certains modules se sont révélés plus compliqués que d'autres. Dès lors, quand les plus faciles étaient bouclés, on se retrouvait pour finaliser ceux qui posaient problème.

A part quelques distractions au niveau du timing et quelques rappels à l'ordre, on peut dire que dans l'ensemble, l'organisation s'est bien déroulée. Nous étions généralement à l'écoute les uns des autres, chacun ayant ses obligations et ses responsabilités et donc, le projet a évolué assez logiquement de manière régulière. 
Certains sont plus individuels et d'autres ont attendu peut-être un peu trop longtemps avant d'appeler à l'aide mais le principal, c'est de s'en être rendu compte à temps et d'avoir fait confiance aux autres membres.
Nous avons vraiment travaillé en équipe, la preuve en est, nous sommes un des seuls groupes a avoir tenu la route ensemble jusqu'au bout ;-)


# Tests Unitaires 

## Test Module News

### **test_get_news**

Ce test nous permet de vérifier :
 
- que le nombre de lignes en réponse à la requête /news avec comme paramètre le code du pays, ici en l'occurence **_'fr'_**, est de 10

- que le nombre de lignes en réponse à la requête /news avec comme paramètre le sujet de l'actualité souhaitée, ici en l'occurence **_'tennis'_**, est de 10

- que la requête /news avec comme paramètre une chaine de caractères ne correspondant à rien, ici en l'occurence **_'qshgnhyrqETVUHQSUUQETUNDol'_**, renvoie bien le message 
> "Désolé nous n'avons pas trouvé d'article en français pour le pays ou le sujet sélectionné"

- que la requête /news avec comme paramètre un code pays ne correspondant à aucun code existant, ici en l'occurence **_'af'_**, renvoie bien le message
> "Désolé nous n'avons pas trouvé d'article en français pour le pays ou le sujet sélectionné"

- que la requête /news avec un paramètre correct mais un lien api corrompu renvoie bien le message 
> "Erreur dans le get"


## Test Module Itinerary

### **test_url_address_origin**

Ce test nous permet de vérifier : 

- la correspondance de l'itinéraire **_Lln-Ottignies_** passé en paramètre de la requête /itinerary, avec l'adresse https renvoyée par la requête. En cas de non-réponse, on aura le message : 
> Mauvais lien
 
- la correspondance de l'itinéraire **_Bruxelles-Namur_** passé en paramètre de la requête /itinerary, avec l'adresse https renvoyée par la requête. En cas de non-réponse, on aura le message : 
> Mauvais lien

### **test_process_request**

Ce test nous permet de vérifier : 

- que la valeur de retour de cette requête, avec comme paramètres des longitudes et des latitudes, est bien **None**


## Test Module Cine

### **test_url**

Ce test nous permet de vérifier : 

- la correspondance de l'adresse demandée dans la requête /cine avec la valeur par défaut **_Lln_**, avec l'adresse https renvoyée par la requête.
En cas de non-réponse, on aura le message : 
> Mauvais lien

- la correspondance de l'adresse demandée dans la requête /cine et la ville de **_Namur_** en paramètre, avec l'adresse https renvoyée par la requête.
En cas de non-réponse, on aura le message : 
> Mauvais lien

### **test_get_cine**

Ce test nous permet de vérifier : 

- la levée d'une erreur **_'Can't fetch Cinema'_** si le paramètre de la requête /cine, en l'occurence ici **_'patate'_**, ne correspond à aucune ville

- la longueur de la chaine de caractère reçue en retour à la requête /cine avec le paramètre **_Rixensart_** est bien de 76 caractères 


# Taux de couverture des tests

|  Modules  | Couverture des tests |
|  -------  | -------------------- |
| cine      | 93 % lines covered   |
| itinerary | 100 % lines covered  |
| news      | 100 % lines covered  |
| request   | 92 % lines covered   |
| resto     | 93 % lines covered   |
| opinion   | 97 % lines covered   |
| weather   | 96 % lines covered   |
| bot       | 58 % lines covered   |

De manière globale, 100% des fichiers ont été testés et 85 % des lignes sont couvertes
Le résultat est concluant. Les 15% restants viennent du module bot car tous les conditions n'ont pas été testées, cela fera partie des améliorations futures.


# Documentation installation du module

## En installant depuis pypi

Veillez à vous trouver dans un environnement virtuel avant de d'introduire la commande ci-dessous : 

```
pip install Bot-Externe
```

## En clonant le repository

---
Dans le cas où vous clonez le repository, veuillez suivre les étapes suivantes en fonction de votre système d'exploitation 

### Configuration de la directory root

***
Dans le dossier **src/data/config.py**, renommez la variable **ROOT_DIRECTORY** comme suit :
```
ROOT_DIRECTORY=nom_du_dossier_contenant_le_projet
```
### Linux

---
```
python3 -m venv env
./env/bin/activate
pip install -r requirements.txt
python main.py
```
### Windows

---
```
python3 -m venv env  
env\Scripts\Activate.ps1
pip install -r requirements.txt 
python main.py
```
# Documentation utilisateur

## Fonctionnalités

Dans n'importe quel chat de l'application, l'utilisateur peut entrer une des commandes suivantes : 

1. **/help** : liste de toutes les commandes et leur utilité
2. **/weather** : température, probabilité de pluie et prévisions (par défaut : LLN)
   * un premier paramètre ***ville*** : choix de la localité
3. **/news** : actualités nationales (par défaut)
   * un paramètre ***pays*** : actualités du pays défini
4. **/itinerary** : lien openstreetmap du trajet souhaité
   * si un seul paramètre ***adresse*** : itinéraire à partir de LLN
   * si deux paramètres ***adresse*** : itinéraire depuis la première adresse entrée
5. **/resto** : liste de restaurants (par défaut : LLN)
   * si un paramètre ***ville*** : restaurants répertoriés dans la ville définie
6. **/cine** : liste des cinémas (par défaut : LLN)
   * si un paramètre ***ville*** : cinémas répertoriés dans la ville définie
7. **/opinion** : mesure de la satisfaction de l'utilisateur
   * paramètre ***positif*** ou ***négatif*** 
   * un deuxième paramètre ***commentaire*** : avis sous forme de chaine de caractères

Pour tester le bot veuillez tout d'abord l'importer dans un fichier python; La liste des commandes disponibles se trouve dans la section Fonctionnalité

```
from Bot.bot import Bot

   if __name__ == "__main__":
      print(Bot("/help"))
```

# Integration du module à l'application commune 

Lors de l'envoi d'un message, dans la vue qui se trouve dans le dossier **src/views/conservation.py**, send_message() teste si le message envoyé par l'utilisateur commence par un /. 

Si c'est le cas, il procède dans un premier temps à une vérification du message pour savoir si, effectivement la commande est dans la liste prédéfinie. La commande est alors traitée si et seulement si les paramètres répondent aux critères exigés. Dans le cas contraire, il renvoie le message d'erreur adéquat.

La réponse sera affichée sur l'interface graphique sous forme de message contenant le résultat du traitement de la commande avec l'heure d'envoi et signé E-Bot.

Exemple ci-dessous : 

```
def send_message(self):
        txt = self.inputs_container.ids.message_input.text

        if txt:
            msg = Message(datetime.now(), txt, "Moi")
            self.messages_container.add_message(msg)
            msg.send_to_db()

            if txt[0] == "/":
                message = Request(txt)

                response_from_bot = str(Bot(message, COMMAND_LIST))

                msg_res = Message(datetime.now(), response_from_bot, "E-Bot")
                self.messages_container.add_message(msg_res, pos="left")

```

# Automatisation du cycle de developpement

Lors d'un release, le module est automatiquement testé sur github via le fichier python-publish.yml qui s'occupe de créeer un environnement où sont installés toutes les dépendances nécessaires au déployement. Puis le workflow s'occupe de Builder le module et établi la connexion avec le site pypi via le token API_BOT_TOKEN et déploie automatiquement le module.

Attention lors d'un mise à jour du bot, la version doit être mise à jour aussi dans le fichier **setup.cfg** et seulement après vient la création du nouveau release