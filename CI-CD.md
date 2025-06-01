
![image](https://github.com/user-attachments/assets/61887f06-43c0-415a-bb9c-d06ec28ec87d)



## Wat is CI/CD en wat zijn de voordelen

Het is een geautomatiseerd proces dat wordt gestart zodra je code pusht.

Dit proces zorgt ervoor dat de code automatisch wordt gebouwd en getest,zodat je snel kunt zien of alles correct werkt en geen fouten bevat.

Het grote voordeel van CI/CD is dat je geen tester team nodig meer hebt. hierdoor kan de developement veel sneller gaan.

---

## stappeplan werking CI/CD

Hier ga ik je uitleggen hoe je CI/CD moet implementeren.



1.Maak een folder op je pc waar in je je files gaat houden van je project.

![cicd1](https://github.com/user-attachments/assets/960528f0-cd53-453a-b0ee-e41af0a52aec)

---

2. open je folder in visual studio code

![cicd5](https://github.com/user-attachments/assets/23f703a9-59fe-414c-becd-b0b3f4911b07)

---

3. laat dit open staan, maar ga eerst naar je github repository en naar settings

![image](https://github.com/user-attachments/assets/de9519f7-72f8-4982-8bb6-c975137e6fc0)

---

4. ga naar Actions

![cicd7](https://github.com/user-attachments/assets/df6a60fc-84ed-40c3-b1a2-984eedd101b1)

---

5. en maak dan een nieuwe repository secret aan

![cicd8](https://github.com/user-attachments/assets/1f6e992a-e780-453f-8e30-c1afb35cfc58)

---

6. in deze secret moet je als naam `DOCKER_USERNAME` typen , en als secret je docker account naam.

![cicd9](https://github.com/user-attachments/assets/c1510526-e9b4-46b9-a3b8-9dc19b9869eb)

---

7. maak ook een `DOCKER_PASSWORD` aan en hier moet je wachtwoord staan van je docker account.

![cicd10](https://github.com/user-attachments/assets/9ecb9eab-2c35-473a-bc76-87af28360b3a)

---

8. nu mag je terug naar visual studio gaan, en gaan we de Build.YML file aanpassen, zorg ervoor dat je `aerjenflaming` aanpast naar jou docker username

`name: Docker image`

`on:`

  `push:`

    `branches: ['main']`

`jobs:`

  `push_to_registry:`

    `name: Push to Docker hub`

    `runs-on: ubuntu-latest`

    `steps:`

      `- name: in the repository`

        `uses: actions/checkout@v3`

      
      `- name: logging in to Docker Hub`

        `uses: docker/login-action@v3`

        `with:`

          `username: ${{ secrets.DOCKER_USERNAME }}`

          `password: ${{ secrets.DOCKER_PASSWORD }}`

      `- name: docker metadata extraction`

        `id: meta`

        `uses: docker/metadata-action@98669ae865ea3cffbcbaa878cf57c20bbf1c6c38`

        `with:`

          `images: aerjenflaming/testjodejsapp`

      
      `- name: docker image building and pushing`

        `uses: docker/build-push-action@ad44023a93711e3deb337508980b4b5e9bcdc5dc`

        `with:`

          `context: .`

          `push: true`

          `tags: ${{ steps.meta.outputs.tags }}`

          `labels: ${{ steps.meta.outputs.labels }}`


![{AAA2109B-315A-4125-8EC0-E87B92D7F280}](https://github.com/user-attachments/assets/90dbad1f-81d6-49eb-ba01-da260addc334)

---

9. Nu dat deze is aangepast , moet je dit pushen via de git bash.

![{BD7C20BE-4A02-4F83-A26E-6FE1CA409025}](https://github.com/user-attachments/assets/094bc6b6-8807-4974-b481-08622992a7f4)

---

10. eens dit gedaan is kun je in je github naar actions gaan, hier moet je ongeveer een minuutje wachten tot dat de tests gedaan zijn.

Als alles goed gaat zal er een blauw of groen bolletje tevoorschijn komen. als dit niet inorde is komt er een rood bolletje.

![cicd12](https://github.com/user-attachments/assets/6762b019-963d-42d4-92b0-9964a4f25288)

---


Ik hoop dat ik je meer uitleg heb kunnen geven over CI/CD







