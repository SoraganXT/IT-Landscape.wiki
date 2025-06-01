## inleiding tot MongoDB

![image](https://github.com/user-attachments/assets/30dafd76-d96d-42bd-991c-9b8acff045d0)


Wat is MongoDB?

MongoDB is een database dat geen sql gebruikt. Het is dus niet hetzelfde als mysql. In plaats van een databse met relaties,

gebruikt MongoDB een database dat documenteert in een JSON File

---

## voordelen NoSQL

Er zijn heel wat voordelen van een noSQL database maar ook nadelen

NOSQL databases zijn heel flexibel wat wil zeggen dat het ideaal is voor een snel veranderend project
Het werkt als een JSON file en is heel gemakkelijk schaalbaar. ook presteert het heel goed bij het schrijven en lezen van de data.

---

## nadelen NoSQL

Zoals eerder al gezegd is het geen database met relaties. hierdoor kun je ook geen joins gebruiken.

---

## Gebruik van MongoDB 

- Real Time applicaties

- Mobiele apps zoals notities

- Sommige CMS'es

---

## installatie mongoDB

1. maak een map aan op je computer

![mongodb1](https://github.com/user-attachments/assets/b3f23b08-7087-45c0-8b28-1cf37e701875)

---

2. maak hier in een .YML bestand aan

![mongodb2](https://github.com/user-attachments/assets/5ffe5e4e-ed99-4a03-a4d2-156a76be73ac)\

---

3. schrijf deze code in je YML file

`version: '3.8'`

`services:`

  `mongodb:`

    `image: mongo`

    `container_name: mongodb`

    `ports:`

      `- "27017:27017"`

    `environment:`

      `MONGO_INITDB_ROOT_USERNAME: admin`

      `MONGO_INITDB_ROOT_PASSWORD: secret`

    `volumes:`

      `- mongodb_data:/data/db`

`volumes:`

  `mongodb_data:`


![mongodb3](https://github.com/user-attachments/assets/c569dcdd-9a11-4f71-b2b1-ce1868f2380e)
---

4. Als je dit opstart via je CMD zoals we ook bij de CMS hadden gedaan krijg je een error op je browser

![mongodb4](https://github.com/user-attachments/assets/2a9d03e9-39db-4f90-8b25-f43de397b343)
![mongodb5](https://github.com/user-attachments/assets/51c6b9f0-5261-48d5-bfd1-7f3b44bf4091)

---

5. We moeten dus een GUI toevoegen zodat je aan je mongoDB kunt. Verander dus de code naar deze code , hierin staat mongo express toegevoegt om te downloaden. dit is de GUI die we gaan gebruiken. Zoals je ziet is er een username en een wachtwoord ingesteld.

![{1D1445D1-C10B-498C-ABB5-CD168B1402E5}](https://github.com/user-attachments/assets/ec02c0b5-56f8-42a9-9fde-791e687c6ac4)

---

6. verwijder je mongodb in  je docker desktop en download het opnieuw in de cmd

![{C5EB0715-F63E-4017-AFFE-8A0FD00282CF}](https://github.com/user-attachments/assets/01d76abe-4c2c-43d7-8093-a80da98b5aaf)

![mongodb7](https://github.com/user-attachments/assets/d23c1191-5e04-4ef6-b86a-7086bfbe2b4b)

---

7. ga naar `http://localhost:8081` en voor het gebruikersnaam admin en het wachtwoord secret in

![mongodb8](https://github.com/user-attachments/assets/01784b6e-176b-4be1-80d7-bd21ac473bc8)

---

8. Als je ingelogd bent zie je deze pagina. dit is je mongodb database  , hierin kun je taloze informatie zien of dingen toevoegen of aanpassen.

![mongodb9](https://github.com/user-attachments/assets/137180bc-45a9-4849-af69-a51ebd821231)

---

## Basiscommandos start en stop en restart voor mongodb

1. dit commando stopt de mongodb container

![mongodb10](https://github.com/user-attachments/assets/b0aa79bf-4861-4607-b727-c523dd1e2ae6)

---

2. dit commando start de mongodb container

![{25575665-1990-49F0-BC9E-659B0726A342}](https://github.com/user-attachments/assets/917b1778-cd71-4b3a-a5c8-660a76580d81)

---

3. dit commando herstart de mongodb container

![mongodb12](https://github.com/user-attachments/assets/069f954d-a711-49d4-8385-391726d656ac)

---

## Backup maken van de database

Het is zeer handig om een backup te maken van je database. zo geraak je je data niet kwijt. Je zou zeker na elke aanpassing een backup maken zodat dit altijd up to date is.

---

1. eerste commado is `docker exec mongodb mongodump --username admin --password secret --authenticationDatabase admin --out /data/backup` dit zal alle data verzamelen die je hebt opgeschreven of gebruikt.

![mongodb13](https://github.com/user-attachments/assets/ca52ae73-f174-4209-bc38-e746812e09c3)

---

2. dit commando zal al die data schrijven naar je pc , zodat je een lokale back up hebt.

![mongodb14](https://github.com/user-attachments/assets/c1a1a013-874b-4e82-a3d7-5178d10b9ce7)










