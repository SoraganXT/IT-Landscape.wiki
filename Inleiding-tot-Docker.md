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

1.Inleiding tot Docker

Docker is een platform dat ontwikkelaars de mogelijkheid biedt om applicaties in containers te distribueren. Een container is een kleine, geïsoleerde ruimte waarin een app werkt met alles wat die app nodig heeft: code, instellingen, bibliotheken en zo verder. Zo draait de app op ieder platform op exact dezelfde manier – op je PC, in de cloud of op een server. Wanneer je niet met Docker werkt loop je bij softwareontwikkeling al snel tegen het probleem aan dat de ene omgeving foutloos werkt, terwijl een andere omgeving foutmeldingen geeft bij het uitproberen van dezelfde app. Denk bijvoorbeeld aan verschillende softwareversies en instellingen. Docker houdt nog echt die details rekening omdat de “werkomgeving” onder de app in één container wordt vastgelegd. Daardoor is altijd bekend hoe de app zich gedraagt en is hij snel en betrouwbaar uit te voeren. Docker biedt meer: het start sneller dan een traditionele virtuele machine, is zuiniger in het gebruik van bijvoorbeeld geheugen. Ook kun je in Docker eenvoudig verschillende containers tegelijkertijd laten draaien zonder dat ze last hebben van elkaar want elke container is geïsoleerd van de andere. Vervoeren, delen of ergens anders publiceren van een container is al net zo makkelijk – net wat je wilt met moderne softwareontwikkeling.

Docker bestaat sinds 2008 en is door dotCloud in Parijs bedacht. In 2013 publiceerde dotCloud het project als open source en werd Docker snel populair. Ook waren inmiddels “big players” zoals Microsoft, Red Hat en Amazon overtuigd van Docker en boden ondersteuning aan. In 2015 werd de start-up al op meer dan 1 miljard dollar gewaardeerd. Het bedrijf richtte zich sinds 2019 op hulpprogramma’s voor ontwikkelaars zoals Docker Desktop en Docker Hub en heeft de businesskant van de software aan Mirantis verkocht. In 2021 is Docker Business voor grotere bedrijven gelanceerd. Vandaag de dag is Docker een essentieel bestanddeel voor IT-oplossingen. Het platform vind je vaak in DevOps-teams, CI/CD-omgevingen, cloudplatforms en bij de ontwikkeling van microservices. Met Docker werken ontwikkelaars niet alleen efficiënter, maar ook gemakkelijker. 

## Installatie-instructies

1. Je moet je navigeren naar de website https://www.docker.com/101-tutorial/ , Hier moet je op download docker desktop drukken.

![docker website 1](https://github.com/user-attachments/assets/00cd8e91-7c34-4277-8529-981b42597b88)

2. Kies de download voor je bestuursysteem, voor de meeste windows systemen zal dit de AMD version zijn.

![docker website 2](https://github.com/user-attachments/assets/afb9f2dd-c19f-4e70-b6b5-88df857a5003)

3. Hier mag je aanvinken dat het een desktop extensie aanmaakt en op oke drukken.

![docker instalation 1](https://github.com/user-attachments/assets/7121eabc-fced-45c8-9144-34b0e222361e)

4. Nu even geduld.. Het programma is zich aan het installeren

![docker instaleren](https://github.com/user-attachments/assets/f20259a6-3455-4e33-9725-fd58c12e3469)

5. Het kan mogelijk zijn dat je uw PC zal moeten herstarten.

![pc restart](https://github.com/user-attachments/assets/33896210-3f47-4461-9307-235567a65bb5)

6. Eens je je pc hebt herstart, mag je akkoord gaan met hun beleid.

![docker subscription accept](https://github.com/user-attachments/assets/c907b1d9-cc34-47d5-bc42-8e926eed7bc8)

7. Het kan ook zijn dat je een popup krijgt van je CMD, hier moet je accepteren om het linux gedeelte van windows te instaleren.

![subsysteemlinuxvoor windows](https://github.com/user-attachments/assets/b921ab10-daf3-4989-8a84-22d7d2e06586)

8. Kies bij dit scherm voor de standaart algemene instellingen.

![recommended settings](https://github.com/user-attachments/assets/6e73c56e-0e47-4cc1-aa94-f7267390da6e)

9. Hier krijg je het scherm voor inteloggen of een account te maken. Kies hiervoor voor welke instantie je dit account gaat gebruiken (Werk of individu).

![inlog sherm](https://github.com/user-attachments/assets/30d4dcf3-d9cc-4550-8539-e7dcb8ce05d1)

10. Docker stuurt je naar google om een account aan te maken of om inteloggen. Na dat je dit hebt gedaan krijg je een popup van google dit mag je aanvinken en op oke drukken. Je wordt terug herleidt naar de applicatie.

![altijd teostaan](https://github.com/user-attachments/assets/f8437473-637b-46e2-bd13-42506bd56cc5)


11. Nu zou je ongeveer dit scherm moeten hebben. Rechstboven staan je initialen van je account , dit betekent dat je bent ingelogd.

![ingelogd](https://github.com/user-attachments/assets/6fef8ac5-4a8c-4a57-949d-5c8ea22bd217)


## Basis Commando's
Nu gaan we het hebben over wat basiscommando' die je helpen met docker werken.
![basis-programmeren](https://github.com/user-attachments/assets/5b7a783f-5483-406a-aed9-74e0985e3031)

1.  dit commando `docker run -dp 80:80 docker/getting-started` zal een image maken en pullen van docker. na dat je dit commando hebt uitgevoerd kun je naar deze site gaan http://localhost/ , en dan krijg je de grote Wiki van docker zelf.

![{0D1EA3E6-52C5-47CC-A320-BB815EC1162A}](https://github.com/user-attachments/assets/f6200163-8b90-44d8-a90c-5013e9c2e353)

2. dit commando `docker version` geeft je weer welke versie je docker is.

![{3B3BE177-0ACE-422B-9FB7-61F250F84FB9}](https://github.com/user-attachments/assets/2a76fb1c-6e41-49c5-b802-b6810c5e3702)

3. Dit commando `docker images` Kun je bekijken welke images je hebt.

![{C45742AB-8030-4B1B-AC49-9A1B74C13BFF}](https://github.com/user-attachments/assets/64778dd8-bed5-4516-b7b8-6bb031f63b6d)

4. dit commando `docker --help` Geeft je alle docker commandos en uitleg. dit is zeer handig

![{1F40E9AD-1F09-4E9D-9B70-E87D76374290}](https://github.com/user-attachments/assets/e874d309-565f-4f2e-9172-90fcd72c5fe5)

5. dit commando `docker ps` zie je welke images aan het runnen zijn

![{D277E800-83A7-48EC-9565-1E8844AED91C}](https://github.com/user-attachments/assets/03b0e088-e269-4aa3-9bd7-bad157366fd8)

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



hier zie je talloze uitelg over de docker compose file zoals de versie , welke poort , welke direction (APP) , alle services. ETC ..