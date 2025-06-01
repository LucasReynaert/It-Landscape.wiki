## CMS

### 1. Inleiding tot Drupal

Drupal is een gratis en open-source contentmanagementframework. Ik heb dit gekozen omdat het een flexibel en krachtig CMS is dat gemakkelijk te gebruiken en aan te passen is.

Hier zijn een paar belangrijke concepten van Drupal:
* Elke afzonderlijke inhoud is een node
* Uitgebreid gebruikersbeheer met verschillende rollen en rechten, waardoor het beheer eenvoudig is
* Mogelijkheid om modules toe te voegen om de website eenvoudig uit te breiden
* Het uiterlijk van de site is gemakkelijk aan te passen met themes

Achterliggende programmeertalen:
* PHP
* Twig

Populaire websites die Drupal gebruiken:
*  Tesla: https://Tesla.com/
*  Nokia: https://Nokia.com/
*  NASA: https://www.nasa.gov/ 
*  Amnesty International: https://www.amnesty.org/

### 2. Opstart instructies

2.1 We starten met docker op te starten en een network aan te maken met <code>docker network create</code>
![image](https://github.com/user-attachments/assets/f27eb904-67e4-48ee-9d69-5bed6138a0de)

Zo maken we een network waar we onze Drupal en database in kunnen zetten zodat ze makkelijk kunnen communiceren.


2.2 Nu maken we een Drupal container aan met <code> docker run --name cv --network cv-network  -p 8080:80 -d drupal </code>
![image](https://github.com/user-attachments/assets/cf18a19b-5ea8-417d-9f27-3efcd70960d4)

2.3 Nu dat we onze Drupal container hebben maken we een MySQL container aan op het zelfde network met 
<code>
docker run -d --name drupalDB  --network cv-network -p 3306:3306  -e MYSQL_DATABASE=drupal -e MYSQL_USER=user -e MYSQL_PASSWORD=password -e MYSQL_ROOT_PASSWORD=password mysql:8
</code>
![image](https://github.com/user-attachments/assets/25623c68-7756-4a62-ae45-3f6a138976a2)

2.4 Nu kunnen we op de site gaan met http://localhost:8080 en krijgen we dit te zien
![image](https://github.com/user-attachments/assets/d0330a39-38ed-4807-9801-732dca4b0f28)

2.5 Selecteer nu u preferenties tot dat u dit krijgt te zien:
![image](https://github.com/user-attachments/assets/48b88ec6-0a51-4011-a95e-aff7f35d8e49)
En vul de velden in met u aangemaakte MySQL database die je in u commando hebt gegeven bij het voorbeeld was dat:
* databasenaam: drupal
* databasegebruikersnaam: user
* databasewachtwoord: password
* host: drupalDB
* poortnummer: 3306
![image](https://github.com/user-attachments/assets/75ae7043-c25b-464f-83e4-9b75c27cec6e)
2.6 Vul nu nog dit in met u gewenste gegevens
![image](https://github.com/user-attachments/assets/9b1d3009-1489-4fb3-89de-1ff870f05dba)

Nu komen we op dit scherm en is alles gereed om te beginnen :)
![image](https://github.com/user-attachments/assets/4bdab277-a133-45f4-aa60-6348c78bc2bc)
![image](https://github.com/user-attachments/assets/9ebd2003-d14d-4171-a637-60b40b80bf0d)

### 3. Jouw CV pagina
Om te beginnen met inhoud toe te voegen op mijn Drupal pagina navigeer ik mij naar de beheren pagina en dan inhoud.
![afbeelding](https://github.com/user-attachments/assets/94cd0aba-d4e1-4cc3-9f3f-7e5dbf60c921)

Nu druk ik op inhoud toevoegen en druk ik op eenvoudige pagina.
![afbeelding](https://github.com/user-attachments/assets/c941c035-1044-4dae-941b-6b1ed552bd46)

En hier kan je alles toevoegen wat je voor u CV pagina nodig heb.
![afbeelding](https://github.com/user-attachments/assets/009c175e-e7c4-4548-bd4e-8518b4f6e50e)

Om een blok toe te voegen druk je op blokken. Dit werkt exact hetzelfde als bij een pagina, voeg er één toe en dan bij structuur kan je die op de gewenste plek plaatsen.
![afbeelding](https://github.com/user-attachments/assets/a0c83089-f599-47bc-b91d-60dd55addebe)
![afbeelding](https://github.com/user-attachments/assets/55c55fdc-d7ed-44ca-8ab2-4370fc69d8e9)



Hier is mijn afgewerkte CV pagina:

![afbeelding](https://github.com/user-attachments/assets/c6c9df99-3b08-4052-a30a-90cc3174f5a2)




 



