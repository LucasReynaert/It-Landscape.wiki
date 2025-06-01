### 1. Inleiding tot MongoDB
MongoDB is een database die data opslaat in een flexibel document-gebaseerd formaat (zoals JSON). In de plaats van tabellen gebruikt MongoDB een collectie van documenten, waarin data wordt opgeslagen als sleutel-waardeparen (elke sleutel is gekoppeld aan een specifieke waarde).

**1.1 Voordelen van een NoSQL database:**

Flexibiliteit: Geen vaste schema's, makkelijk aan te passen

Schaalbaarheid: Werkt heel goed met grote hoeveelheden data (horizontale scaling)
![afbeelding](https://github.com/user-attachments/assets/a727e91c-20af-4fff-be1f-f26409e65848)

Snellere ontwikkeling: Zie flexibiliteit

Snelheid: MongoDB is veel sneller dan een relationele database

**1.2 Praktische toepassingen van MongoDB:**

Product data management: MongoDB is perfect voor product data management. Het maakt het mogelijk om alle data te beheren in één groot centraal systeem.

FACEIT: Grote gamebedrijven zoals FACEIT gebruiken MongoDB om een goede interactieve service te bieden aan gebruikers.

### 2. Installatie
**A. Instructies voor het starten van een MongoDB container**

**1. Om te beginnen met de installatie run je dit commando :** <code>docker run --name Database -d mongo:tag</code>
* --name is de naam dat je geeft aan u container
* mongo:tag is de versie van MongoDB en als je tag weglaat is het automatisch de laatste versie
![image](https://github.com/user-attachments/assets/5c251eaa-f104-41bf-bf4e-b27ae58b4228)

**2. Na dat kunnen we controleren of MongoDB draait:** <code>docker ps</code>
![image](https://github.com/user-attachments/assets/2ba1f0e8-0c4e-4c57-8a20-482be1776250)

**3. Nu connecteren we met onze nieuwe database:** <code>docker exec -it database mongosh</code>
![image](https://github.com/user-attachments/assets/c2c097e9-4f27-4b07-81cc-c523d372081c)

**B. Voorbeelden van docker commando's voor het beheren van een MongoDB container(alles is hoofdletter gevoelig)**

**1. <code>show dbs</code>: Met dit commando toon je al de bestaande databases**

![image](https://github.com/user-attachments/assets/8fbc2640-4486-4993-9fcd-a7539327b582)

**2. <code>use test</code>: Met dit commando wissel je data de db test en als die niet bestaat wordt die voor jou aangemaakt**

![image](https://github.com/user-attachments/assets/54a230ce-002e-4adc-b10b-8dc55033cf5e)
![image](https://github.com/user-attachments/assets/4d24416b-6da8-4df7-b07c-2c7b3d9bc420)

**3. <code>db.createCollection("name")</code>: Zo maak je een collectie aan**

![image](https://github.com/user-attachments/assets/629a8990-2604-4601-be9d-ffe34e033ecc)

**4. <code>db.name.insertone({naam:"Lucas",age:23})</code>: Voeg één document toe**

![image](https://github.com/user-attachments/assets/57bd34d1-d473-4bf8-a1c2-412b2fe212d6)

**5. <code>show collections</code>: laat alle tabellen zien in mijn database**

![image](https://github.com/user-attachments/assets/8fa38f6a-b719-4b02-be44-3ccb847bd7bb)

**6. <code>db.name.find()</code>: toon alle tabellen in name**

![image](https://github.com/user-attachments/assets/578c4ada-ad2a-4bb7-822d-cdc6ab35045e)

**Je kan ook specifiek zoeken door bij find({}) een specifiek veld met en waarde in te geven**

![image](https://github.com/user-attachments/assets/736f22e2-0d0e-46b9-bbaf-cca07aaebe3d)

**7. <code>db.name.deleteOne({})</code>: verwijder een waarde uit tabel**

![image](https://github.com/user-attachments/assets/9826c592-f6c3-486d-bbea-ecdc2df70d9d)

**8. <code>db.name.updateOne({}{$set{}})</code>: update een waarde uit tabel met $set is de waarde die je wil updaten**

![image](https://github.com/user-attachments/assets/f6b9e47a-4efd-4523-a531-48a152e1c2c1)

**9. <code>db.stats()</code>: toon de statistieken van de huidige database**

![image](https://github.com/user-attachments/assets/fd17d040-4170-4f31-a8c5-7d28ee06b224)

**10. <code>db.name.drop()</code>: verwijder de tabel met de naam**

![image](https://github.com/user-attachments/assets/da75ec0b-f6c3-4a4e-9f08-65979c84d23f)

**11. <code>db.dropDatabase()</code>: verwijder de huidige database waarin je zit**

![image](https://github.com/user-attachments/assets/52ec815f-aef7-4ad6-9d6b-313a760f2284)

**C. Bijkomstige installaties voor beheer**

**1. Voor mijn beheer software ga ik mongo express gebruiken u kan dat downloaden met dit commando: <code>docker run -d  --name mongo-express  --link database:mongo  -p 8081:8081  -e ME_CONFIG_MONGODB_SERVER=mongo -e ME_CONFIG_BASICAUTH_USERNAME=admin  -e ME_CONFIG_BASICAUTH_PASSWORD=password  mongo-express</code>**
* -p 8081:8081: mongo express luistert op poort 8081
* --link database:mongo: mongo express wordt gelinkt met mijn bestaande database container
* -e ME_CONFIG_MONGODB_SERVER=mongo -e ME_CONFIG_BASICAUTH_USERNAME=admin  -e ME_CONFIG_BASICAUTH_PASSWORD=password: geeft alles mee zoals database username en password

![image](https://github.com/user-attachments/assets/01999cf7-bf00-4637-af03-2d5fc0443078)

**2. Na dat te runnen kunnen we via http://localhost:8081/ op onze beheer software met username: admin en password: password**
![image](https://github.com/user-attachments/assets/9eeeeb1a-c0e9-4f8b-8bb1-5a76ecad53f1)

**3. Via de UI kunnen we alles beheren zoals een database toevoegen door vanboven een naam in te geven en op CREATE DATABASE te klikken**
![image](https://github.com/user-attachments/assets/c914cad6-e13e-48db-bf59-aac77ef30170)

**4. Deze kunnen we dan weer verder beheren door op VIEW te klikken en hier kunnen we van alles doen zoals data importeren,exporteren en verwijderen**
![image](https://github.com/user-attachments/assets/d1fdabf8-cf8a-4730-8060-648c62199e02)

**5. Hier kunnen we nog eens op VIEW klikken kunnen we data toevoegen,verwijderen en aanpassen**
![image](https://github.com/user-attachments/assets/7f14b2ae-e7c1-45ca-8a2c-06b0db0be090)

### 3. Beheer
**1. Back-ups: voor een backup te maken heb je het commando <code>docker exec database mongodump --out /data/backup</code>**
* Waarin database de naam is van de container
* /data/backup is de map waar de backup komt te staan
![image](https://github.com/user-attachments/assets/c9b21ec2-c458-4e70-a168-9a4a1e087c8b)

**2. Back-up terugzetten: om deze backup dan te gebruiken gebruik je: <code>docker exec -i database mongorestore /data/backup</code>**
![image](https://github.com/user-attachments/assets/36c7dc0f-6152-403d-b816-3baeb2cd2848)

**3. Schaalbaarheid**

Voor schaalbaarheid go ik docker compose gebruiken met deze docker-compose file:
<code>
version: 
services:
  mongo1:
    hostname: mongo1
    container_name: mongo1
    image: mongo:latest
    ports:
      - "27017:27017"
    volumes:
      - mongo_data1:/data/db
    command: ["mongod", "--replSet", "rs0", "--dbpath", "/data/db"]
    networks:
      - mongo-network
</code><code>
  mongo2:
    hostname: mongo2
    container_name: mongo2
    image: mongo:latest
    ports:
      - "27018:27017"
    volumes:
      - mongo_data2:/data/db
    command: ["mongod", "--replSet", "rs0", "--dbpath", "/data/db"]
    networks:
      - mongo-network
</code><code>
  mongo3:
    hostname: mongo3
    container_name: mongo3
    image: mongo:latest
    ports:
      - "27019:27017"
    volumes:
      - mongo_data3:/data/db
    command: ["mongod", "--replSet", "rs0", "--dbpath", "/data/db"]
    networks:
      - mongo-network
</code><code>
volumes:
  mongo_data1:
  mongo_data2:
  mongo_data3:
</code><code>
networks:
  mongo-network:
    driver: bridge 
</code>
bron:(https://codezup.com/mongodb-docker-scalable-cluster-deployment-guide/)
Na deze file te runnen met docker compose up heb ik 3 mongoDB containers runnen.

![image](https://github.com/user-attachments/assets/b12c68ff-49f8-4f7d-8287-f81efe92eae4)

Nu maken we een replica set(een groep van containers die samen een cluster vormen) door in één van onze mongoDB containers te gaan. Met:
<code>
rs.initiate({
    "_id" : "rs0",
    "members" : [
        {
            "_id": 0,
            "host": "mongo1:27017"
        },
        {
            "_id": 1,
            "host": "mongo2:27017"
        },
        {
            "_id": 2,
            "host": "mongo3:27017"
        }
    ]
})
</code>
En nu hebben we een cluster van mongoDB containers.

![image](https://github.com/user-attachments/assets/52b702f1-badb-46ed-9784-b8d48b6f2144)

Het voordeel van een cluster is dat je al u data verspreid over meerdere servers en een hoge beschikbaarheid hebt(als een server uitvalt neemt de andere het over).

**4. Volumes**
Om te beginnen met volumes maken we er eerst één aan met <code>docker volume create mongo-VOL</code>

![image](https://github.com/user-attachments/assets/911b0c2c-9f0a-4ffb-9f8d-9bd419b3b65b)

En nu koppelen we een MongoDB container met onze volume met <code>docker run -d --name mongoVOL -v mongo-VOL:/data/db  mongo</code>
* -v mongo-data:/data/db koppelt het volume mongo-VOL aan de container in map /data/db
![image](https://github.com/user-attachments/assets/890b4c68-cc4c-4133-b092-0c5d3a9bb090)

Nu blijft mijn data op dat volume staan zelfs verwijder ik mijn container.























