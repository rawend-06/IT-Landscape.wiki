|  |  |
|---|---|
| <img src="https://github.com/rawend-06/IT-Landscape/blob/main/Mongodb/images/logo.png" width="120" /> | Navigatie <br> • [Wat is MongoDB?](#wat-is-mongodb) <br> • [Praktische toepassingen](#praktische-toepassingen-van-mongodb) <br> • [Installatie](#installatie) <br> • [Beheer commando's](#beheer-commandos) <br> • [Backup maken](#backup-maken) <br> • [Schaalbaarheid](#schaalbaarheid) <br> • [Hulpmiddelen](#hulpmiddelen) |

---

## Wat is MongoDB?

MongoDB is een **NoSQL-database** die gegevens opslaat in flexibele, JSON-achtige documenten in plaats van in tabellen zoals bij relationele databases.
Een belangrijk voordeel is dat je **geen vast schema** nodig hebt, waardoor je makkelijk data kunt aanpassen en opschalen tijdens de ontwikkeling.
Daarnaast is MongoDB goed schaalbaar en kan het grote hoeveelheden data efficiënt verwerken door gegevens te verdelen over meerdere servers.

> [!TIP]
> MongoDB slaat data op als documenten (JSON), waardoor het veel flexibeler is dan een klassieke SQL-database.

---

## Praktische toepassingen van MongoDB

- **Web- en mobiele apps** om gebruikersdata op te slaan.
- **Real-time data** zoals klikgedrag of sensoren analyseren.
- **Opslag van content** en grote hoeveelheden logs.

---

## Installatie

**Vereisten:**
- Docker Desktop
- VS Code
- Terminal

1. Maak in de folder een bestand `docker-compose.yml` aan
2. Voeg de volgende inhoud toe aan het bestand:

```yaml
services:
  mongodb:
    image: mongo:7.0
    container_name: mongodb
    restart: always
    ports:
      - "27017:27017"
    environment:
      MONGO_INITDB_ROOT_USERNAME: admin
      MONGO_INITDB_ROOT_PASSWORD: geheimwachtwoord
    volumes:
      - mongodb_data:/data/db

  mongo-express:
    image: mongo-express:latest
    container_name: mongo-express
    restart: always
    ports:
      - "8081:8081"
    environment:
      ME_CONFIG_MONGODB_ADMINUSERNAME: admin
      ME_CONFIG_MONGODB_ADMINPASSWORD: geheimwachtwoord
      ME_CONFIG_MONGODB_URL: mongodb://admin:geheimwachtwoord@mongodb:27017/
      ME_CONFIG_BASICAUTH: false
    depends_on:
      - mongodb

volumes:
  mongodb_data:
```

3. Start de containers met het commando: `docker compose up -d`
4. Open uw browser en navigeer naar `http://localhost:8081`
5. Typ rechtsboven de naam van je nieuwe database en klik op **Create Database**

> [!IMPORTANT]
> Als poort `27017` al in gebruik is, pas dit aan in het `docker-compose.yml` bestand.

### Screenshots Installatie

<details>
<summary><b>Klik om screenshots te tonen</b></summary>
<br>

<table>
  <tr>
    <td><img src="https://github.com/rawend-06/IT-Landscape/blob/main/Mongodb/images/instalatie.png?raw=1" width="443" /></td>
    <td><img src="https://github.com/rawend-06/IT-Landscape/blob/main/Mongodb/images/instalatie1.png?raw=1" width="443" /></td>
  </tr>
  <tr>
    <td><img src="https://github.com/rawend-06/IT-Landscape/blob/main/Mongodb/images/instalatie2.png?raw=1" width="443" /></td>
    <td><img src="https://github.com/rawend-06/IT-Landscape/blob/main/Mongodb/images/instalatie3.png?raw=1" width="443" /></td>
  </tr>
  <tr>
    <td><img src="https://github.com/rawend-06/IT-Landscape/blob/main/Mongodb/images/instalatie4.png?raw=1" width="443" /></td>
    <td><img src="https://github.com/rawend-06/IT-Landscape/blob/main/Mongodb/images/instalatie5.png?raw=1" width="443" /></td>
  </tr>
</table>

</details>

---

## Beheer commando's

| Commando | Beschrijving |
|---|---|
| `docker compose up -d` | Start de MongoDB en Mongo Express containers |
| `docker compose down` | Stop en verwijder de containers |
| `docker volume ls` | Toon alle volumes |
| `docker exec -it mongodb mongosh -u admin -p geheimwachtwoord --authenticationDatabase admin` | Open een shell in de MongoDB container |
| `docker exec mongo-express bash` | Open een shell in de Mongo Express container |
| `show dbs` | Toon alle databases |
| `db.gebruikers.insertOne({})` | Voeg een nieuw document toe aan de 'gebruikers' collectie |
| `db.gebruikers.find()` | Toon alle documenten in de 'gebruikers' collectie |

### Screenshots Beheer commando's

<details>
<summary><b>Klik om screenshots te tonen</b></summary>
<br>

<table>
  <tr>
    <td><img src="https://github.com/rawend-06/IT-Landscape/blob/main/Mongodb/images/beheren1.png?raw=1" width="443" /></td>
    <td><img src="https://github.com/rawend-06/IT-Landscape/blob/main/Mongodb/images/beheren2.png?raw=1" width="443" /></td>
  </tr>
  <tr>
    <td><img src="https://github.com/rawend-06/IT-Landscape/blob/main/Mongodb/images/beheren3.png?raw=1" width="443" /></td>
    <td><img src="https://github.com/rawend-06/IT-Landscape/blob/main/Mongodb/images/beheren4.png?raw=1" width="443" /></td>
  </tr>
</table>

</details>

---

## Backup maken

1. Maak een database-backup en zet die in een map in de container:
```bash
docker exec mongodb mongodump --username admin --password geheimwachtwoord --authenticationDatabase admin --out /data/backup
```

2. Kopieer de backup van de container naar je lokale machine:
```bash
docker cp mongodb:/data/backup ./backup
```

3. Als je alles opnieuw opstart kan je nog steeds je oude gegevens zien, omdat die in een **volume** staan dat niet verwijderd wordt als je de containers verwijdert.

> [!NOTE]
> Volumes zorgen voor **persistente opslag** — je data blijft bewaard ook na `docker compose down`.

<img src="https://github.com/rawend-06/IT-Landscape/blob/main/Mongodb/images/backup.png?raw=1" width="500" />


---

## Schaalbaarheid

Schaalbaarheid betekent dat je database makkelijk kan **meegroeien** als je meer data of gebruikers krijgt.

- **Sharding** — Verdeling van data over meerdere servers.
- **Replica Set** — Meerdere MongoDB instanties draaien samen voor hoge beschikbaarheid.

1. Pas de `docker-compose.yml` aan voor een replica set:

```yaml
services:
  mongo1:
    image: mongo:7.0
    container_name: mongo1
    command: mongod --replSet rs0 --bind_ip_all
    ports:
      - "27017:27017"
    volumes:
      - mongo1_data:/data/db
  mongo2:
    image: mongo:7.0
    container_name: mongo2
    command: mongod --replSet rs0 --bind_ip_all
    ports:
      - "27018:27017"
    volumes:
      - mongo2_data:/data/db
  mongo3:
    image: mongo:7.0
    container_name: mongo3
    command: mongod --replSet rs0 --bind_ip_all
    ports:
      - "27019:27017"
    volumes:
      - mongo3_data:/data/db
  mongo-express:
    image: mongo-express:latest
    container_name: mongo-express
    restart: always
    ports:
      - "8081:8081"
    environment:
      ME_CONFIG_MONGODB_URL: mongodb://mongo1:27017,mongo2:27017,mongo3:27017/?replicaSet=rs0
      ME_CONFIG_BASICAUTH: false
    depends_on:
      - mongo1
      - mongo2
      - mongo3
volumes:
  mongo1_data:
  mongo2_data:
  mongo3_data:
```

2. Start de replica set op:
```bash
docker exec -it mongo1 mongosh --eval "rs.initiate()"
```

### Screenshots Schaalbaarheid

<details>
<summary><b>Klik om screenshots te tonen</b></summary>
<br>

<table>
  <tr>
    <td><img src="https://github.com/rawend-06/IT-Landscape/blob/main/Mongodb/images/schaalbaarheid1.png?raw=1" width="443" /></td>
    <td><img src="https://github.com/rawend-06/IT-Landscape/blob/main/Mongodb/images/schaalbaarheid2.png?raw=1" width="443" /></td>
  </tr>
  <tr>
    <td><img src="https://github.com/rawend-06/IT-Landscape/blob/main/Mongodb/images/schaalbaarheid3.png?raw=1" width="443" /></td>
    <td><img src="https://github.com/rawend-06/IT-Landscape/blob/main/Mongodb/images/schaalbaarheid4.png?raw=1" width="443" /></td>
  </tr>
  <tr>
    <td><img src="https://github.com/rawend-06/IT-Landscape/blob/main/Mongodb/images/schaalbaarheid5.png?raw=1" width="443" /></td>
    <td><img src="https://github.com/rawend-06/IT-Landscape/blob/main/Mongodb/images/schaalbaarheid6.png?raw=1" width="443" /></td>
  </tr>
</table>

</details>

---

## Hulpmiddelen

- [MongoDB Documentatie](https://www.mongodb.com/docs/)
- [MongoDB Docker Hub](https://hub.docker.com/_/mongo)
- [MongoDB Express Documentatie](https://hub.docker.com/_/mongo-express)
