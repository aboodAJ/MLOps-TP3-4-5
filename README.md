# TP3
### Initialisation de DVC dans le projet

![alt text](images/image.png)

### Versionner les données brutes avec DVC

On doit d'abord versionner les fichier dvc dans data, mais non pas .csv, on modifie .gitgnore
![alt text](images/image-2.png)

Puis on ajoute les donnees au DVC

![alt text](images/image-1.png)

![alt text](images/image-3.png)

### Configuration d’un remote DVC

![alt text](images/image-4.png)

### Push des données dans le remote DVC

![alt text](images/image-5.png)

### imulation d’une collaboration : supprimer localement et récupérer depuis DVC

![alt text](images/image-6.png)

### Versionner les données transformées

On ajoute processed.csv et train_stats.dvc au stage

![alt text](images/image-7.png)

Puis commit et push

![alt text](images/image-8.png)

### Création d’un pipeline reproductible dvc.yaml

##### Crée un pipeline

je doit enlevé 

![alt text](images/image-9.png)

![alt text](images/image-10.png)

puis on crée le pipeline

![alt text](images/image-11.png)

##### Ajoute l'étape d’entraînement

![alt text](images/image-12.png)

##### Evaluation du model

![alt text](images/image-13.png)

##### Versionne

![alt text](images/image-14.png)

### duire automatiquement tout le pipeline

![alt text](images/image-22.png)

# TP4

### Créer le dépôt GitHub et connecter le remote

![alt text](images/image-15.png)

### Définir les secrets GitHub

![alt text](images/image-18.png)

![alt text](images/image-19.png)

### Créer le workflow CI/CD

![alt text](images/image-21.png)

### Commit et push

![alt text](images/image-20.png)

![alt text](images/image-23.png)

# TP5

### Vérifier l’installation de Docker

![alt text](images/image-25.png)

### Lancer un serveur Nginx dans un conteneur

![alt text](images/image-27.png)

![alt text](images/image-28.png)

![alt text](images/image-29.png)

### Ouvrir un shell Linux isolé dans un conteneur

Lancez un conteneur Linux interactif (exemple avec ubuntu)

![alt text](images/image-30.png)

Installez un paquet (eg. curl)

![alt text](images/image-31.png)

Quittez le shell

![alt text](images/image-32.png)

Supprimez ce conteneur

![alt text](images/image-33.png)


### Comprendre la structure d’une commande docker run

![alt text](images/image-34.png)

- -d : détaché (arrière-plan)
- -name demo-nginx : nom du conteneur
- -p 8080:80 : port hôte 8080 → port conteneur 80
- nginx : images/image utilisée

### Conteneuriser l’API churn du projet mlops-lab-01

![alt text](images/image-35.png)

### Créer un fichier requirements.txt pour l’images/image Docker

![alt text](images/image-36.png)

### Créer un Dockerfile pour l’API churn (avec python 3.12 au lieu de 3.10)

![alt text](images/image-40.png)

### Préparer un modèle actif avant de construire l’images/image

![alt text](images/image-38.png)

### Construire l’images/image Docker du projet churn

![alt text](images/image-39.png)

### Lancer l’API churn dans un conteneur

![alt text](images/image-41.png)

![alt text](images/image-42.png)

### Vérifier les logs générés à l’intérieur du conteneur

![alt text](images/image-44.png)

### Orchestration locale avec Docker Compose

![alt text](images/image-46.png)

### Démarrer l’API via Docker Compose

![alt text](images/image-47.png)

![alt text](images/image-48.png)

### Lancer les services en arrière-plan et observer les logs

![alt text](images/image-49.png)

test:

![alt text](images/image-50.png)

Arrêtez les services:

![alt text](images/image-51.png)

### lier Docker Compose au reste du cours (Git + DVC)

