## Waarom wordpress

Ik heb al ervaring met wordpress, omdat ik er vroeger veel heb mee gewerkt.
ik vind wordpress een hele handige tool voor websites mee te maken. het is een heel gebruiksvriendelijke omgeving om snel text, afbeeldingen en lay outs toe te passen of te kiezen. Wordpress is ook gratis , maar je kan uiteraard ook abonnementen nemen.
omdat het zo gebruiksvriendelijk is , wordt wordpress heel veel gebruikt en zijn heel veel websites op het internet hierop gemaakt.

bijvoorbeeld:
-CNN
-Spotify
-TED

Ook biedt wordpress een gemakkelijke toegankelijkheid naar Docker toe en hebben ze ook veel plugins.

## Opstart instructies met Docker

Hier ga ik uitleggen hoe je Wordpress kan gebruiken met Docker.

1. Maak een map aan met de naam wordpress docker of een gelijke naam zodat je dit terug vindt.

![wordpress1](https://github.com/user-attachments/assets/882a99fc-f5e3-468b-a494-175e7546400c)

2. Maak een .YML bestand aan in dit mapje 

![wordpress2](https://github.com/user-attachments/assets/c0431a88-4c20-4d71-ac9b-33f70e08f49d)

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

4.
