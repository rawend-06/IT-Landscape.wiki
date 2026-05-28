# CI/CD

|  |  |
|---|---|
| <img src="https://github.com/rawend-06/IT-Landscape/blob/main/cicd/images/logo.png" width="120" /> | Navigatie <br> • [Wat is een CI/CD Pipeline?](#wat-is-een-cicd-pipeline) <br> • [Voordelen van CI/CD](#voordelen-van-cicd) <br> • [Hoe maak je een CI/CD Pipeline?](#hoe-maak-je-een-cicd-pipeline) <br> • [Screenshots](#screenshots) |

---

## Wat is een CI/CD Pipeline?

**CI/CD** staat voor **Continuous Integration / Continuous Delivery of Deployment**.  
Het is een manier van werken waarbij elke codewijziging automatisch wordt **gebouwd en gecontroleerd** (bijv. testen) via een pipeline.  
Daarna wordt de software of een artifact zoals een Docker image automatisch geleverd of gedeployed naar een omgeving of registry (zoals GitHub Packages/GHCR).  
Het doel is sneller, betrouwbaarder en herhaalbaar software opleveren met minder menselijke fouten.

> [!TIP]
> Een CI/CD pipeline zorgt ervoor dat je **nooit meer manueel hoeft te builden of deployen**.

---

## Voordelen van CI/CD

| Voordeel | Uitleg |
|---|---|
| **Snellere feedback** | Je ziet meteen of je code werkt na elke push |
| **Minder fouten** | Automatische checks vangen problemen vroegtijdig op |
| **Betere samenwerking** | Iedereen werkt met dezelfde geautomatiseerde processen |
| **Minder handmatig werk** | De pipeline doet het zware werk voor jou |

> [!NOTE]
> Hoe vaker je pusht, hoe sneller je fouten ontdekt en oplost.

---

## Hoe maak je een CI/CD Pipeline?

1. Maak een applicatie aan
2. Maak een `Dockerfile` aan in je projectmap
3. Zet de juiste gegevens in de `Dockerfile`
4. Maak een map `.github` aan in de root van je repo  
   Maak daarin een map `workflows`
5. Maak in de map `workflows` een `.yml` bestand aan (bv. `docker-publish.yml`)
6. Zet de juiste stappen en configuratie in dat `.yml` bestand
7. Push alles naar GitHub
8. Ga in je repo naar het tabblad **Actions** — daar moet een workflow staan met een groen bolletje
9. Nu zal elke keer als je een wijziging pusht naar GitHub, de pipeline automatisch worden uitgevoerd en krijg je feedback over het resultaat van de build.

> [!IMPORTANT]
> De `.github/workflows/` map moet in de **root van je repository** staan, anders herkent GitHub de action niet.




## Screenshots

<details>
<summary><b>Klik om screenshots te tonen</b></summary>
<br>

<table>
  <tr>
    <td><img src="https://github.com/rawend-06/IT-Landscape/blob/main/cicd/images/applicatieEnDockerFile.png?raw=1" width="443" /></td>
    <td><img src="https://github.com/rawend-06/IT-Landscape/blob/main/cicd/images/ymlBestand.png?raw=1" width="443" /></td>
  </tr>
  <tr>
    <td><img src="https://github.com/rawend-06/IT-Landscape/blob/main/cicd/images/eerstePush.png?raw=1" width="443" /></td>
    <td><img src="https://github.com/rawend-06/IT-Landscape/blob/main/cicd/images/2dePush.png?raw=1" width="443" /></td>
  </tr>
  <tr>
    <td><img src="https://github.com/rawend-06/IT-Landscape/blob/main/cicd/images/testen.png?raw=1" width="443" /></td>
  </tr>
</table>

</details>
