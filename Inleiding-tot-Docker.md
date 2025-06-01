## Wiki Docker

![logo](https://github.com/user-attachments/assets/a91e3366-d6f3-441b-999d-baf538bcb907)

## Inleiding
We gaan het in deze wiki hebben over het gebruik en bestaan van Docker.

Deze punten zullen we bespreken in deze wiki:

- Inleiding tot Docker
- Installatie-instructies 
- Basiscommando’s
- Uitleg Dockerfile's
- Uitleg Docker Compose

---

1.Inleiding tot Docker

Docker is een platform waarmee ontwikkelaars applicaties in zogeheten containers kunnen draaien. Zo een container bevat alles wat een app nodig heeft  code, instellingen en bibliotheken ,zodat deze overal op dezelfde manier werkt. Dit voorkomt problemen door verschillen in omgevingen, zoals softwareversies.

Je kunt meerdere containers tegelijk draaien, volledig geïsoleerd van elkaar. Ook het delen en verplaatsen van containers is eenvoudig, wat goed is voor moderne softwareontwikkeling.

Docker werd in 2008 bedacht onder naam dotCloud en in 2013 werd het docker genoemd na een samenwerking met redhat.  Grote bedrijven als Microsoft en Amazon sloten zich al snel aan. Sinds 2019 richt Docker zich op tools voor ontwikkelaars, zoals Docker Desktop en Docker Hub.

---

## Installatie-instructies

1. Je moet je navigeren naar de website https://www.docker.com/101-tutorial/ , Hier moet je op download docker desktop drukken.

![docker website 1](https://github.com/user-attachments/assets/00cd8e91-7c34-4277-8529-981b42597b88)

---

2. Kies de download voor je bestuursysteem, voor de meeste windows systemen zal dit de AMD version zijn.

![docker website 2](https://github.com/user-attachments/assets/afb9f2dd-c19f-4e70-b6b5-88df857a5003)

---

3. Hier mag je aanvinken dat het een desktop extensie aanmaakt en op oke drukken.

![docker instalation 1](https://github.com/user-attachments/assets/7121eabc-fced-45c8-9144-34b0e222361e)

---

4. Nu even geduld.. Het programma is zich aan het installeren

![docker instaleren](https://github.com/user-attachments/assets/f20259a6-3455-4e33-9725-fd58c12e3469)

---

5. Het kan mogelijk zijn dat je uw PC zal moeten herstarten.

![pc restart](https://github.com/user-attachments/assets/33896210-3f47-4461-9307-235567a65bb5)

---

6. Eens je je pc hebt herstart, mag je akkoord gaan met hun beleid.

![docker subscription accept](https://github.com/user-attachments/assets/c907b1d9-cc34-47d5-bc42-8e926eed7bc8)

---

7. Het kan ook zijn dat je een popup krijgt van je CMD, hier moet je accepteren om het linux gedeelte van windows te instaleren.

![subsysteemlinuxvoor windows](https://github.com/user-attachments/assets/b921ab10-daf3-4989-8a84-22d7d2e06586)

---

8. Kies bij dit scherm voor de standaart algemene instellingen.

![recommended settings](https://github.com/user-attachments/assets/6e73c56e-0e47-4cc1-aa94-f7267390da6e)

---

9. Hier krijg je het scherm voor inteloggen of een account te maken. Kies hiervoor voor welke instantie je dit account gaat gebruiken (Werk of individu).

![inlog sherm](https://github.com/user-attachments/assets/30d4dcf3-d9cc-4550-8539-e7dcb8ce05d1)

---

10. Docker stuurt je naar google om een account aan te maken of om inteloggen. Na dat je dit hebt gedaan krijg je een popup van google dit mag je aanvinken en op oke drukken. Je wordt terug herleidt naar de applicatie.

![altijd teostaan](https://github.com/user-attachments/assets/f8437473-637b-46e2-bd13-42506bd56cc5)

---


11. Nu zou je ongeveer dit scherm moeten hebben. Rechstboven staan je initialen van je account , dit betekent dat je bent ingelogd.

![ingelogd](https://github.com/user-attachments/assets/6fef8ac5-4a8c-4a57-949d-5c8ea22bd217)

---


## Basis Commando's
Nu gaan we het hebben over wat basiscommando' die je helpen met docker werken.
![basis-programmeren](https://github.com/user-attachments/assets/5b7a783f-5483-406a-aed9-74e0985e3031)

---

1.  dit commando `docker run -dp 80:80 docker/getting-started` zal een image maken en pullen van docker. na dat je dit commando hebt uitgevoerd kun je naar deze site gaan http://localhost/ , en dan krijg je de grote Wiki van docker zelf.

![{0D1EA3E6-52C5-47CC-A320-BB815EC1162A}](https://github.com/user-attachments/assets/f6200163-8b90-44d8-a90c-5013e9c2e353)

---

2. dit commando `docker version` geeft je weer welke versie je docker is.

![{3B3BE177-0ACE-422B-9FB7-61F250F84FB9}](https://github.com/user-attachments/assets/2a76fb1c-6e41-49c5-b802-b6810c5e3702)

---

3. Dit commando `docker images` Kun je bekijken welke images je hebt.

![{C45742AB-8030-4B1B-AC49-9A1B74C13BFF}](https://github.com/user-attachments/assets/64778dd8-bed5-4516-b7b8-6bb031f63b6d)

---

4. dit commando `docker --help` Geeft je alle docker commandos en uitleg. dit is zeer handig

![{1F40E9AD-1F09-4E9D-9B70-E87D76374290}](https://github.com/user-attachments/assets/e874d309-565f-4f2e-9172-90fcd72c5fe5)

---

5. dit commando `docker ps` zie je welke images aan het runnen zijn

![{D277E800-83A7-48EC-9565-1E8844AED91C}](https://github.com/user-attachments/assets/03b0e088-e269-4aa3-9bd7-bad157366fd8)

---

6. In de docker desktop kan je heel simpel een container starten, stoppen of verwijderen

![{E739C8F0-6A48-4406-BF82-EEDB786C7698}](https://github.com/user-attachments/assets/90a778eb-d3c4-4a3d-b4e6-df47e8b6c990)

---

## Dockerfile
Een dockerfile is een text bestand die je kan aanmaken in visual studio code. het doel van dit text-bestand is om als een blueprint zicht te gedragen.
Hierin bevat dus informatie :
welke basis-image gebruikt moet worden. 
Welke bestanden moeten worden gekopieerd.
Welke commando’s moet worden uitgevoerd .
Wat het startcommando is als de container draait.
Het is dus een soort blueprint waarin alles zit voor een docker image mee te maken en te runnen.

Zo ziet een Dockerfile eruit :
![{1686641A-6669-4B05-80C9-E65D211CB168}](https://github.com/user-attachments/assets/c1682b4e-e3b3-4014-83fd-cd4852259dee)


uitleg lijn per lijn 

`FROM python:3.10`
gebruikt de officiele python image van docker

`WORKDIR /app`
zorgt ervoor dat de werkmap naar APP wordt gezet

`COPY helloworld.txt .`
zal helloworld.txt naar de container kopieren

`RUN pip install -r helloworld.txt`
installeert alle nodige python librarys vanuit de helloworld.txt

`COPY . .`
dit kopieert al de rest van files of code naar de container

`CMD ["python", "main.py"]`
dit zal er voor zorgen dat als we het opstarten  main.py zal gebruiken.

---

## docker compose
Met docker compose kun je meerdere docker  containers opstarten met 1 bestand.
hierdoor moet je niet continue docker run commandos uitvoeren.
je kunt dus met docker compose met 1 commando u hele aplicatie laten opstarten dus website en database etc.
een voorbeeld va neen docker compose file is 



`version: '3.9'`

`services:`

  `web:`

    `build: .`

    `ports:`

      `- "5000:5000"`

    `volumes:`

      `- .:/app`

    `depends_on:`

      `- mongo`

    `environment:`

      `- MONGO_URI=mongodb://mongo:27017/mydatabase`


  `mongo:`

    `image: mongo:6`

    `ports:`

      `- "27017:27017"`

    `volumes:`

      `- mongo-data:/data/db`

`volumes:`

  `mongo-data:`



hier zie je talloze uitleg over de docker compose file zoals de versie , welke poort , welke direction (APP) , alle services. ETC ..