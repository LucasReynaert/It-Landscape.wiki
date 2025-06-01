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

**B. Voorbeelden van docker commando's voor het beheren van een MongoDB container**

**1. <code>show dbs</code>: Met dit commando toon je al de bestaande databases**

![image](https://github.com/user-attachments/assets/8fbc2640-4486-4993-9fcd-a7539327b582)

**2. <code>use test</code>: Met dit commando wissel je data de db test en als die niet bestaat wordt die voor jou aangemaakt**

![image](https://github.com/user-attachments/assets/54a230ce-002e-4adc-b10b-8dc55033cf5e)
![image](https://github.com/user-attachments/assets/4d24416b-6da8-4df7-b07c-2c7b3d9bc420)

**3. <code>db.createCollection("name")</code>: Zo maak je een collectie aan**

![image](https://github.com/user-attachments/assets/629a8990-2604-4601-be9d-ffe34e033ecc)

**4. <code>db.name.insertone({naam:"Lucas",age:23})</code>: Voeg één document toe**
![image](https://github.com/user-attachments/assets/57bd34d1-d473-4bf8-a1c2-412b2fe212d6)



