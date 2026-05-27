# CMS

|  |  |
|---|---|
| <img src="https://github.com/rawend-06/IT-Landscape/blob/main/CMS/Images/logo_cms.png?raw=1" width="120" /> | Navigatie  <br> • [Wat is een CMS?](#wat-is-een-cms) <br> • [WordPress en waarom?](#wordpress-en-waarom) <br> • [Opstart-instructies](#opstart-instructies) <br> • [Hulpbronnen](#hulpbronnen) <br> • [ Setup Screenshots](#setup-screenshots) <br> • [CV pagina bouwen](#cv-pagina-bouwen) <br> • [ Screenshots CV pagina bouwen](#screenshots-cv-pagina-bouwen) |

---

## Wat is een CMS?

CMS staat voor **Content Management System**. Het is een softwaretoepassing die wordt gebruikt om digitale inhoud te **creëren, beheren en publiceren**.  
Met een CMS kunnen gebruikers zonder technische kennis gemakkelijk webpagina's, blogs, artikelen en andere soorten inhoud maken en bewerken.  
Het biedt een gebruiksvriendelijke interface waarmee gebruikers tekst, afbeeldingen, video's en andere media kunnen toevoegen en organiseren.

> [!TIP]
> Een CMS helpt je om **content te beheren zonder alles zelf te programmeren**.

---

## WordPress en waarom?

Ik heb **WordPress** gekozen omdat het de meest gebruikte CMS is en je veel plugins kan gebruiken.  
Het heeft een grote community, is developer-vriendelijk en super flexibel: je kan er van alles mee maken.

Voor mijn project was het front-end gedeelte (**CSS**) belangrijk.  
Ik heb bij mijn project zelf extra styling geschreven met CSS.

> [!NOTE]
> Hou je site veilig: update WordPress + plugins en gebruik sterke wachtwoorden.

---

## Opstart-instructies

**Vereisten:**
- Docker Desktop
- VS Code
- Terminal

1. Maak de projectmap aan: `mkdir (naam-van-de-map)`  
   Ga naar de map: `cd (naam-van-de-map)`
2. Maak een bestand `docker-compose.yml`
3. Start de containers met: `docker compose up -d`
4. Controleer containers: `docker ps`
5. Open in je browser: `http://localhost:8080` en vul je gegevens in
6. Log in 

> [!IMPORTANT]
> Als `8080` al gebruikt wordt, pas dit aan naar bv. `8081:80`.

---

## Hulpbronnen

- [WordPress Docker Hub](https://hub.docker.com/_/wordpress)
- [MySQL Docker Hub](https://hub.docker.com/_/mysql)
- [Docker Compose Documentation](https://docs.docker.com/compose/)



###  Setup Screenshots

<details>
<summary><b>Klik om screenshots te tonen</b></summary>
<br>

<table>
  <tr>
    <td><img src="https://github.com/rawend-06/IT-Landscape/blob/main/CMS/Images/CMSImagesstap1-map-aanmaken.png.png?raw=1" width="443" /></td>
    <td><img src="https://github.com/rawend-06/IT-Landscape/blob/main/CMS/Images/CMSImagesstap2-docker-compose-up.png.png?raw=1" width="443" /></td>
  </tr>
  <tr>
    <td><img src="https://github.com/rawend-06/IT-Landscape/blob/main/CMS/Images/CMSImagesstap3-docker-compose-up.png.png?raw=1" width="443" /></td>
    <td><img src="https://github.com/rawend-06/IT-Landscape/blob/main/CMS/Images/CMSImagesstap4-docker-ps.png.png?raw=1" width="443" /></td>
  </tr>
  <tr>
    <td><img src="https://github.com/rawend-06/IT-Landscape/blob/main/CMS/Images/CMSImagesstap5-installatie-wizard.png.png?raw=1" width="443" /></td>
    <td><img src="https://github.com/rawend-06/IT-Landscape/blob/main/CMS/Images/CMSImagesstap6-installatie-ingevuld.png.png?raw=1" width="443" /></td>
  </tr>
  <tr>
    <td><img src="https://github.com/rawend-06/IT-Landscape/blob/main/CMS/Images/CMSImagesstap7-dashboard.png.png?raw=1" width="443" /></td>
    <td></td>
  </tr>
</table>

</details>

---

## CV pagina bouwen

1. Thema kiezen  
2. Pagina's aanmaken  
3. Inhoud toevoegen  
4. Pagina's publiceren  
5. Instellen als homepage  
6. Thema aanpassen  
7. Klaar: `http://localhost:8080`

> [!TIP]
> Zet in je CV zeker: **Over mij**, **Skills**, **Opleiding**, **Projecten**, **Contact**.



###  Screenshots CV pagina bouwen

<details>
<summary><b>Klik om screenshots te tonen</b></summary>
<br>

<table>
  <tr>
    <td><img src="https://github.com/rawend-06/IT-Landscape/blob/main/CMS/Images/CMSImagesstap8-thema-zoeken.png.png?raw=1" width="443" /></td>
    <td><img src="https://github.com/rawend-06/IT-Landscape/blob/main/CMS/Images/CMSImagesstap9-pagina%20aanmaken1.png?raw=1" width="443" /></td>
  </tr>
  <tr>
    <td><img src="https://github.com/rawend-06/IT-Landscape/blob/main/CMS/Images/CMSImagesstap10-pagina-aanmaken.png.png?raw=1" width="443" /></td>
    <td><img src="https://github.com/rawend-06/IT-Landscape/blob/main/CMS/Images/CMSImagesstap12-pagina-gepubliceerd.png.png?raw=1" width="443" /></td>
  </tr>
  <tr>
    <td><img src="https://github.com/rawend-06/IT-Landscape/blob/main/CMS/Images/CMSImagesstap13-homepage-instellen.png.png?raw=1" width="443" /></td>
    <td><img src="https://github.com/rawend-06/IT-Landscape/blob/main/CMS/Images/CMSImagesstap14-customizer.png.png?raw=1" width="443" /></td>
  </tr>
  <tr>
    <td><img src="https://github.com/rawend-06/IT-Landscape/blob/main/CMS/Images/CMSImagesstap15-eindresultaat.png.png?raw=1" width="443" /></td>
    <td><img src="https://github.com/rawend-06/IT-Landscape/blob/main/CMS/Images/CV.png?raw=1" width="443" /></td>
  </tr>
</table>

</details>