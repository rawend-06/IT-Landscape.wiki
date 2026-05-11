
<div style="display: flex; align-items: center; gap: 20px;">
  <h1>Docker</h1>
  <img src="https://github.com/rawend-06/IT-Landscape/blob/main/Docker/Imagen_docker/docker_120x120.png" width="120"  >
</div>

---

## Wat is Docker en waarvoor wordt het gebruikt?

Docker is een platform dat IT’ers vaak gebruiken om software die ze hebben ontwikkeld in containers te plaatsen.  
Doordat de software in een container zit, kun je deze overal uitvoeren en blijft het altijd hetzelfde, ongeacht het systeem of de omgeving.  
Het is snel, eenvoudig en zorgt ervoor dat applicaties consistent draaien op elke machine.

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

onderaande pagina kunt u de installatie Screenshots vinden
 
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

## 📸 Installatie Screenshots

<div style="display: flex; flex-wrap: wrap; gap: 10px;">
  <img src="https://github.com/rawend-06/IT-Landscape/blob/main/Docker/Imagen_docker/installeren1.png" width="500">
  <img src="https://github.com/rawend-06/IT-Landscape/blob/main/Docker/Imagen_docker/installeren2.png" width="500">
  <img src="https://github.com/rawend-06/IT-Landscape/blob/main/Docker/Imagen_docker/installeren3.png" width="500">
  <img src="https://github.com/rawend-06/IT-Landscape/blob/main/Docker/Imagen_docker/installeren4.png" width="500">
  <img src="https://github.com/rawend-06/IT-Landscape/blob/main/Docker/Imagen_docker/installeren5.png" width="500">
  <img src="https://github.com/rawend-06/IT-Landscape/blob/main/Docker/Imagen_docker/installeren6.png" width="500">
  <img src="https://github.com/rawend-06/IT-Landscape/blob/main/Docker/Imagen_docker/installeren7.png" width="500">
  <img src="https://github.com/rawend-06/IT-Landscape/blob/main/Docker/Imagen_docker/installeren8.png" width="500">
  <img src="https://github.com/rawend-06/IT-Landscape/blob/main/Docker/Imagen_docker/installeren9.png" width="500">
  <img src="https://github.com/rawend-06/IT-Landscape/blob/main/Docker/Imagen_docker/installeren10.png" width="500">
</div>

---


## 📸 Commando Screenshots

<div style="display: flex; flex-wrap: wrap; gap: 10px;">
  <img src="https://github.com/rawend-06/IT-Landscape/blob/main/Docker/Imagen_docker/comandos1.png" width="600">
  <img src="https://github.com/rawend-06/IT-Landscape/blob/main/Docker/Imagen_docker/comandos2.png" width="600">
  <img src="https://github.com/rawend-06/IT-Landscape/blob/main/Docker/Imagen_docker/comandos3.png" width="600">
  <img src="https://github.com/rawend-06/IT-Landscape/blob/main/Docker/Imagen_docker/comandos4.png" width="600">
  <img src="https://github.com/rawend-06/IT-Landscape/blob/main/Docker/Imagen_docker/comandos5.png" width="600">
  <img src="https://github.com/rawend-06/IT-Landscape/blob/main/Docker/Imagen_docker/comandos7.png" width="600">
  <img src="https://github.com/rawend-06/IT-Landscape/blob/main/Docker/Imagen_docker/comandos8.png" width="600">
  <img src="https://github.com/rawend-06/IT-Landscape/blob/main/Docker/Imagen_docker/comandos9.png" width="600">
</div>

---

## 📸 Dockerfile & Compose

<div style="display: flex; gap: 20px;">
  <img src="https://github.com/rawend-06/IT-Landscape/blob/main/Docker/Imagen_docker/dockerfile.png" width="600">
  <img src="https://github.com/rawend-06/IT-Landscape/blob/main/Docker/Imagen_docker/dockerCompose.png" width="600">
</div>