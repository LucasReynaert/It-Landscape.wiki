# Welkom bij mijn IT-Landscape wiki!
In deze wiki gaan we het hebben over docker,cms,mongoDB en ten laatste CICD.
Dus pak maar en snack en iets om te drinken en geniet.

## 1. Docker

### 1.1 Inleiding ![Docker-Emblem-2824623119](https://github.com/user-attachments/assets/dea8ce75-6771-43d3-9b82-f513a91d75a8)
Docker is een open-source containerization platform waarin je je applicatie en dependencies in één pakketje stopt en dat noem je een container. Dit wordt gebruikt om het eeuwenoude probleem op te lossen waarin de applicatie werkt op de developers computer maar niet op de server. Containers zijn licht en kunnen makkelijk verplaatst worden waardoor je Docker image (blauwdruk van je Docker container) op elke computer kan runnen als een Docker container zonder problemen.

Docker is gemaakt in 2013 om deels VM's te vervangen door lichtere en snellere containers. Dit wordt gebruikt door AWS, Azure Cloud en nog veel andere grote en kleine bedrijven voor de portabiliteit van de applicatie en het makkelijke schaalbare aspect.
### 1.2 Installatie
Stap 1. Navigeer naar de https://www.docker.com/ website

![image](https://github.com/user-attachments/assets/4542a24d-04d3-4cfa-95ff-20bc9b882565)

Stap 2. Druk op download docker desktop knop en selecteer u OS en open de gedownloade installer

![image](https://github.com/user-attachments/assets/9358d9bb-0fd9-4e26-a189-62c0c8c48c57)

Stap 3. Run door de installer

![image](https://github.com/user-attachments/assets/d9f060a8-b3d4-406d-9e3f-99dfe8333706)

Nu hebt u Docker geïnstalleerd en bent u klaar om het te gebruiken. U kan eventueel door de tutorial gaan om Docker gewoon te worden : https://www.docker.com/101-tutorial/.

![image](https://github.com/user-attachments/assets/dffb5e0f-7578-474f-9054-5c1d189c3f3d)

### 1.3 Basiscommando’s

1.3.1 docker run : Dit is een commando dat word gebruikt om een nieuwe container te starten gebaseerd op een specifieke image
bv. docker run hello-world

![image](https://github.com/user-attachments/assets/5376c2e8-7235-4b5a-a9f4-eab622d6588e)

1.3.2 docker build : Dit commando maakt een nieuwe Docker image gebaseerd op de Dockerfile in u directory 

bv. docker build -t test

![image](https://github.com/user-attachments/assets/1a66cbdc-ce5f-40fc-800e-a5f10533d6a9)

Je hebt voor dit commando ook meerdere opties:
* -t of --tag : geeft een tag aan de image
* -f of --file : specificeert een atlernatieve Dockerfile
* --build-arg : geeft een argument door aan de Dockerfile
* --no-cache : Voorkomt cashing waardoor er altijd iets nieuws gebouwd word
* --pull : Forceer het pullen van de nieuwste versie van de image
* -q of --quiet: Minimaliseert de output

1.3.3 docker images : Dit commando lijst al de Docker images op u pc
![image](https://github.com/user-attachments/assets/7fc17abe-ec42-443f-9e4e-636c92ea1252)

1.3.4 docker ps : Dit commando lijst al de actieve containers
![image](https://github.com/user-attachments/assets/f54336ea-6ebf-4107-9485-51ebfc5b126b)

1.3.5 docker stop : Stopt de aangegeven container bv. docker stop getting-started-todo-app
![image](https://github.com/user-attachments/assets/14a3909c-fd34-4e66-af88-4019dea91b65)

1.3.6 docker rm : Verwijderd de aangeveven container bv. docker rm angry_carson
![image](https://github.com/user-attachments/assets/7752427f-f5db-4aab-b202-8cc93256dea6)

1.3.7 docker pull : Dit commando pulled de laatste docker image van een docker register bv. docker pull ubuntu
![image](https://github.com/user-attachments/assets/dfb4c22f-e5a2-4ccb-9d65-2834db635b32)
Je hebt voor dit commando meerdere opties:
* :latest : pulled de laatste versie van de gevraagde image(default tag)
* :1.2 : pulled de image met gegeven versie 

1.3.8 docker push : Dit commando push een gegeven dokcer image naar een dokcer register bv. dock push test

1.3.9 docker exec : Dit commando opent eem command prompt om de gegeven container bv. 
![image](https://github.com/user-attachments/assets/08b7fa14-2d86-4058-8d3b-08ca0b8555f1)

1.3.10 docker-compose : Dit commando is een tool voor het definiëren en het runnen van meerdere containers gebruikt makende van een YAML file
![image](https://github.com/user-attachments/assets/f31d0659-80f1-48fb-9664-33d380986dcc)

### 1.4 DockerFile


Een Dockerfile is een blauwdruk van een Docker container. Hierin word stap voor stap beschreven hoe u docker container moet opgemaakt worden.
Hier is een voorbeeld van een DockerFile.

FROM python:3.12 //gebruik python 3.12
WORKDIR /usr/local/app //zet het pad naar /usr/local/app


COPY requirements.txt ./ //kopieer requirements.txt naar werk directory
RUN pip install --no-cache-dir -r requirements.txt //installeer python dependencies


COPY src ./src //kopieer de source naar de container map
EXPOSE 5000 //de container luistert naar poort 5000


RUN useradd app //maak een gebruiker app aan
USER app //zet gebruiker naar app zodat je in cmd niet de root bent(dit is veiliger)

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8080"] //de instructie om de container te starten

### 1.5 Docker Compose

Docker Compose is een tool waarmee je meerdere containers kunt runnen en beheren met één configuratiebestand (docker-compose.yml). Compose maakt het makkelijk om je services, volumes en netwerken te beheren in één YAML-bestand. Deze tool is ideaal voor developers die meerdere dingen tegelijk willen draaien, zoals een backend, database en frontend. Je werkt zo volledig in isolatie, waardoor je geen compatibiliteitsproblemen hebt met verschillende versies. Hiermee kun je ook makkelijk productiesystemen simuleren. Je gebruikt deze tool met het commando:
docker compose up, en sluit het af met:
docker compose down.

Hier zijn nog een paar commando's:

* docker compose logs : Dit commando laat je alle logs bekijken
* docker compose logs -f : Dit commando laat je live logs volgen
* docker compose exec web bash : Dit commando opent een shell in een container
* docker compose up db : Dit commando start slechts één container
* docker compose up -d : Dit commando laat alles op de achtergrond draaien

Hieronder is een voorbeeld van een docker-compose.yml-bestand:
<code>
services:
  app:
    image: node:18-alpine  # Gebruikt Node.js versie 18 met Linux (Alpine)
    command: sh -c "yarn install && yarn run dev"  # Installeert dependencies en start de applicatie in dev-mode
    ports:
      - 127.0.0.1:3000:3000  # Verbindt poort 3000 van de container met poort 3000 op de host
    working_dir: /app  # Zet de werkmap in de container op /app
    volumes:
      - ./:/app  # Mount de huidige map naar de /app map in de container
    environment:
      MYSQL_HOST: mysql  # Verwijst naar de mysql-container
      MYSQL_USER: root  # Gebruikt de rootgebruiker
      MYSQL_PASSWORD: secret  # Stelt het wachtwoord in op 'secret'
      MYSQL_DB: todos  # De naam van de database die gebruikt wordt
</code>
<code>
  mysql:
    image: mysql:8.0  # Gebruikt MySQL versie 8.0
    volumes:
      - todo-mysql-data:/var/lib/mysql  # Slaat de databasegegevens op in het genoemde volume
    environment:
      MYSQL_ROOT_PASSWORD: secret  # Stelt het wachtwoord in op 'secret'
      MYSQL_DATABASE: todos  # Maakt automatisch een database aan met de naam 'todos'
</code>
<code>
volumes:
  todo-mysql-data:  # Definieert een volume voor permanente opslag van de MySQL-gegevens 
</code>




