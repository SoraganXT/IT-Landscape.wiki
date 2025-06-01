
![image](https://github.com/user-attachments/assets/72d86edf-d917-4475-acf1-625d837c5a72)



## Waarom wordpress

Ik heb al ervaring met wordpress, omdat ik er vroeger veel heb mee gewerkt.
ik vind wordpress een hele handige tool voor websites mee te maken. het is een heel gebruiksvriendelijke omgeving om snel text, afbeeldingen en lay outs toe te passen of te kiezen. Wordpress is ook gratis , maar je kan uiteraard ook abonnementen nemen.
omdat het zo gebruiksvriendelijk is , wordt wordpress heel veel gebruikt en zijn heel veel websites op het internet hierop gemaakt.

bijvoorbeeld:

- CNN

- Spotify

- TED

Ook biedt wordpress een gemakkelijke toegankelijkheid naar Docker toe en hebben ze ook veel plugins.

---

## Opstart instructies met Docker

Hier ga ik uitleggen hoe je Wordpress kan gebruiken met Docker.

1. Maak een map aan met de naam wordpress docker of een gelijke naam zodat je dit terug vindt.

![wordpress1](https://github.com/user-attachments/assets/882a99fc-f5e3-468b-a494-175e7546400c)

---

2. Maak een .YML bestand aan in dit mapje 

![wordpress2](https://github.com/user-attachments/assets/c0431a88-4c20-4d71-ac9b-33f70e08f49d)

---

3. voeg in dit bestand deze lijnen code toe en zorg ervoor dat je dit opslaat. Deze code zorgt ervoor dat je wordpress en mysql (databsae nodig voor opteslaan van data) installeert

`version: '3.9'`

`services:`

  `wordpress:`

    `image: wordpress:latest`

    `ports:`
      `- "8000:80
"`
    `environment:`

      `WORDPRESS_DB_HOST: db`

      `WORDPRESS_DB_USER: wordpress`

      `WORDPRESS_DB_PASSWORD: wordpress`

      `WORDPRESS_DB_NAME: wordpress`

    `volumes:`

      `- wordpress_data:/var/www/html`

  `db:`

    `image: mysql:5.7`

    `environment:`

      `MYSQL_DATABASE: wordpress`

      `MYSQL_USER: wordpress`

      `MYSQL_PASSWORD: wordpress`

      `MYSQL_ROOT_PASSWORD: rootpassword`

    `volumes:`

      `- db_data:/var/lib/mysql`

`volumes:`

  `wordpress_data:`

  `db_data:`

![wordpress3](https://github.com/user-attachments/assets/154d2ed5-fd59-4b47-b89c-c92bc998cd17)

---

4. Sla da bestand op en ga naar je CMD, navigger naar het mapje , zorg er wel voor dat je docker desktop open hebt staan op je computer

![wordpress4](https://github.com/user-attachments/assets/1aefd82f-d4b1-4283-9522-899d5dd44668)

---

5. Voer dit commanndo uit `docker-compose up -d`

![wordpress5](https://github.com/user-attachments/assets/cf3883f2-ef1d-48ae-ad32-4596330724fa)

---

6. Na dat je het commando hebt uitgevoerd moet je wachten tot dat het installeert.

![wordpress6](https://github.com/user-attachments/assets/e428b4f0-66bb-4e01-94ca-34b3263af094)

---

7. ga naar je browser en open deze link `http://localhost:8000`

![wordpress7](https://github.com/user-attachments/assets/8e1b2d3d-c9b6-4ec8-a26d-c3fa3992a809)

---

8. op deze pagina kan je  de taal kiezen waarin de Wordpress lay out staat.

![wordpress8](https://github.com/user-attachments/assets/88b791ef-0e58-4e1c-87f4-76486fe3e682)

---

9. Nu krijg je een log in venster , vul je naam in , je email adress en kies een wachtwoord. als je op verder klikt zul je moeten inloggen.

![wordpress9](https://github.com/user-attachments/assets/f007f625-4ab1-45ce-8f55-154a6e95b07c)

---

10. Je komt dan uit op deze pagina 

![wordpress10](https://github.com/user-attachments/assets/c34f613a-47aa-4e3a-8e03-7d0d34b49c01)

---

## simpele CV maken

Hier ga ik je kort uitleggen hoe je een simpele cv maakt.

---

1. maak een nieuwe pagina aan

![wordpress11](https://github.com/user-attachments/assets/013fe15b-56bb-4e13-9ee7-69e75e27568b)

---

2. kies een layout waarin je je CV wilt maken

![wordpress12](https://github.com/user-attachments/assets/da7d0c7a-122c-4e6d-bd28-5ddb1e6c8d5e)

---

3. Je kunt text aanpassen door er dubbel op te klikken en de text te verwijderen en een nieuwe text te schrijven.

![wordpress13](https://github.com/user-attachments/assets/eeca3bbc-7aae-4c7c-bcba-d9088f144dc8)

---

4. met deze tools kan je bijvoorbeeld het lettertypen aan passen of een afbeelding links of rechtser plaatsen op de pagina.

![wordpress14](https://github.com/user-attachments/assets/436915c6-85a4-4042-bac7-45e3d98acedf)
![wordpress15](https://github.com/user-attachments/assets/0c7e159b-c35e-4d6a-84e2-f96b50e6c870)

---

5. Een afbeelding kan je toevoegen door deze erin te slepen uit je afbeelding mapje van je computer.

Dit is dan ook het resultaat van de cv

![wordpres16](https://github.com/user-attachments/assets/48fc065a-6062-42b9-b9d8-d5853df5575a)

---


Ik hoop je hierbij een goede basis te geven met hoe je een wordpress pagina maakt en aanpast via docker.








