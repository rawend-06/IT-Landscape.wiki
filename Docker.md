# Docker

|  |  |
|---|---|
| <img src="https://github.com/rawend-06/IT-Landscape/blob/main/Docker/Imagen_docker/docker_120x120.png?raw=1" width="120" /> | > **📌 Navigatie**  <br> • [Wat is Docker?](#wat-is-docker-en-waarvoor-wordt-het-gebruikt) <br> • [Installatie Docker](#installatie-docker) <br> • [Basis commando’s](#basis-commandos) <br> • [Dockerfile](#dockerfile) <br> • [Docker Compose](#docker-compose) <br> • [📸 Dockerfile & Compose](#dockerfile--compose) |

---

## Wat is Docker en waarvoor wordt het gebruikt?

Docker is een platform dat IT’ers vaak gebruiken om software die ze hebben ontwikkeld in containers te plaatsen.  
Doordat de software in een container zit, kun je deze overal uitvoeren en blijft het altijd hetzelfde, ongeacht het systeem of de omgeving.  
Het is snel, eenvoudig en zorgt ervoor dat applicaties consistent draaien op elke machine.

> [!TIP]
> Docker zorgt ervoor dat je applicatie **overal hetzelfde werkt**, ongeacht het systeem.

---

## Installatie Docker

### Volg deze stappen:

1. Ga naar de officiële Docker website  
   👉 https://www.docker.com/products/docker-desktop  
2. Klik op **Download Docker Desktop**  
3. Kies jouw besturingssysteem  
4. Open het gedownloade bestand  
5. Start de installatie  
6. Bevestig de installatie  
7. Kies opties (zoals snelkoppeling)  
8. Wacht tot installatie klaar is  
9. Klik op **Close**  
10. Start Docker en log in  
11. Klaar ✅  

> [!IMPORTANT]
> Hieronder kan je de installatie screenshots openen.

### 📸 Installatie Screenshots

<details>
<summary><b>Klik om screenshots te tonen</b></summary>
<br>

<table>
<tr>
<td><img src="https://github.com/rawend-06/IT-Landscape/blob/main/Docker/Imagen_docker/installeren1.png?raw=1" width="443" /></td>
<td><img src="https://github.com/rawend-06/IT-Landscape/blob/main/Docker/Imagen_docker/installeren2.png?raw=1" width="443" /></td>
</tr>
<tr>
<td><img src="https://github.com/rawend-06/IT-Landscape/blob/main/Docker/Imagen_docker/installeren3.png?raw=1" width="443" /></td>
<td><img src="https://github.com/rawend-06/IT-Landscape/blob/main/Docker/Imagen_docker/installeren4.png?raw=1" width="443" /></td>
</tr>
<tr>
<td><img src="https://github.com/rawend-06/IT-Landscape/blob/main/Docker/Imagen_docker/installeren5.png?raw=1" width="443" /></td>
<td><img src="https://github.com/rawend-06/IT-Landscape/blob/main/Docker/Imagen_docker/installeren6.png?raw=1" width="443" /></td>
</tr>
<tr>
<td><img src="https://github.com/rawend-06/IT-Landscape/blob/main/Docker/Imagen_docker/installeren7.png?raw=1" width="443" /></td>
<td><img src="https://github.com/rawend-06/IT-Landscape/blob/main/Docker/Imagen_docker/installeren8.png?raw=1" width="443" /></td>
</tr>
<tr>
<td><img src="https://github.com/rawend-06/IT-Landscape/blob/main/Docker/Imagen_docker/installeren9.png?raw=1" width="443" /></td>
<td><img src="https://github.com/rawend-06/IT-Landscape/blob/main/Docker/Imagen_docker/installeren10.png?raw=1" width="443" /></td>
</tr>
</table>

</details>

---

## Basis commando's

- **cd [map]** → Ga naar directory  
- **docker compose up -d** → Start containers  
- **docker ps** → Toon actieve containers  
- **docker ps -a** → Toon alle containers  
- **docker images** → Toon images  
- **docker pull python** → Download image  
- **docker rmi python** → Verwijder image  
- **docker logs container** → Bekijk logs  
- **docker --version** → Toon versie  
- **docker compose down -v** → Stop containers  

> [!NOTE]
> Hieronder staan screenshots van de werking van de commando’s.

### 📸 Commando Screenshots


<details>
<summary><b>Klik om screenshots te tonen</b></summary>
<br>

<table>
<tr>
<td><img src="https://github.com/rawend-06/IT-Landscape/blob/main/Docker/Imagen_docker/comandos1.png?raw=1" width="443"></td>
<td><img src="https://github.com/rawend-06/IT-Landscape/blob/main/Docker/Imagen_docker/comandos2.png?raw=1" width="443"></td>
</tr>

<tr>
<td><img src="https://github.com/rawend-06/IT-Landscape/blob/main/Docker/Imagen_docker/comandos3.png?raw=1" width="443"></td>
<td><img src="https://github.com/rawend-06/IT-Landscape/blob/main/Docker/Imagen_docker/comandos4.png?raw=1" width="443"></td>
</tr>

<tr>
<td><img src="https://github.com/rawend-06/IT-Landscape/blob/main/Docker/Imagen_docker/comandos5.png?raw=1" width="443"></td>
<td><img src="https://github.com/rawend-06/IT-Landscape/blob/main/Docker/Imagen_docker/comandos6.png?raw=1" width="443"></td>
</tr>

<tr>
<td><img src="https://github.com/rawend-06/IT-Landscape/blob/main/Docker/Imagen_docker/comandos7.png?raw=1" width="443"></td>
<td><img src="https://github.com/rawend-06/IT-Landscape/blob/main/Docker/Imagen_docker/comandos8.png?raw=1" width="443"></td>
</tr>

<tr>
<td><img src="https://github.com/rawend-06/IT-Landscape/blob/main/Docker/Imagen_docker/comandos9.png?raw=1" width="443"></td>
<td><img src="https://github.com/rawend-06/IT-Landscape/blob/main/Docker/Imagen_docker/comandos10.png?raw=1" width="443"></td>
</tr>

<tr>
<td><img src="https://github.com/rawend-06/IT-Landscape/blob/main/Docker/Imagen_docker/comandos11.png?raw=1" width="443"></td>

</tr>
</table>

</details>


---

## Dockerfile

Een Dockerfile is een tekstbestand waarin staat hoe jouw applicatie gebouwd moet worden.  
Docker volgt deze stappen automatisch om telkens dezelfde image te maken.  

👉 Hierdoor werkt je applicatie overal hetzelfde.

---

## Docker Compose

Docker Compose gebruik je om meerdere containers tegelijk te beheren.  

Met één bestand (`docker-compose.yml`) beschrijf je:  
- welke services je nodig hebt  
- hoe ze samenwerken  
- instellingen  

👉 Daarna start je alles met één commando `docker compose up -d`.

---

## 📸 Dockerfile & Compose {#dockerfile--compose}

<table>
<tr>
<td><img src="https://github.com/rawend-06/IT-Landscape/blob/main/Docker/Imagen_docker/dockerfile.png?raw=1" width="443" /></td>
<td><img src="https://github.com/rawend-06/IT-Landscape/blob/main/Docker/Imagen_docker/dockerCompose.png?raw=1" width="443" /></td>
</tr>
</table>
