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

1.3.1 docker run
Dit is een commando dat word gebruikt om een nieuwe container te starten gebaseerd op een specifieke image
bv. docker run hello-world

![image](https://github.com/user-attachments/assets/5376c2e8-7235-4b5a-a9f4-eab622d6588e)

1.3.2 docker build
Dit commando maakt een nieuwe Docker image gebaseerd op de Dockerfile in u directory 

bv. docker build -t test

![image](https://github.com/user-attachments/assets/1a66cbdc-ce5f-40fc-800e-a5f10533d6a9)

Je hebt voor dit commando ook meerdere opties:
* fdsrf


