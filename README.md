# Jhipster Petclinic Microservices

**Que change vraiment un découpage en microservices ?** Ce dépôt reprend le domaine de [Petclinic en monolithe](https://github.com/vmartowicz/vmz-jhipster-petclinic) et le répartit entre trois services, pour montrer ce que l'on gagne et ce qu'il faut gérer en plus.

```mermaid
flowchart LR
  UI[Angular] --> GW[Gateway réactive]
  GW --> C[customer<br/>propriétaires, animaux] --> DC[(PostgreSQL)]
  GW --> V[vet<br/>vétérinaires, spécialités] --> DV[(PostgreSQL)]
  GW --> R[visit<br/>visites] --> DR[(PostgreSQL)]
  GW -.-> K[Consul<br/>annuaire des services]
```

- **Architecture :** une gateway et trois services Spring Boot 4.2 (Java 21), avec une base PostgreSQL par service en production et une authentification JWT.
- **Le problème à résoudre :** une visite ne connaît que l'identifiant de l'animal, car son nom appartient à un autre service.
- **Ce que j'ai fait :** le découpage, décrit dans [`jhi-petclinic-microservice.jdl`](jhi-petclinic-microservice.jdl), et [une API composite](petclinic/src/main/java/fr/vmz/jhipster/petclinic/web/rest/CompositeResource.java) dans la gateway. Elle ajoute le nom de l'animal à chaque visite, avec un circuit breaker pour les pannes du service `customer`. J'ai aussi mené les montées de version depuis Spring Boot 3.4. Le reste est généré par JHipster 9.5.
- **Le même domaine, autrement :** en [monolithe](https://github.com/vmartowicz/vmz-jhipster-petclinic) et en [architecture hexagonale avec Seed4J](https://github.com/vmartowicz/vmz-seed4j-petclinic).

Je suis Vincent Martowicz, développeur et architecte Java freelance à Bordeaux. [Mon site](https://www.vincent-martowicz.fr/) · [Malt](https://www.malt.fr/profile/vmartowicz) · [LinkedIn](https://www.linkedin.com/in/vincentmartowicz/)

---

## Development

### Start yours dependencies services:

#### To start the registry, run :
```
sudo docker compose -f petclinic/src/main/docker/consul.yml up -d
```
#### To start yours application microservices, run:
```
cd customer && ./mvnw
cd vet && ./mvnw
cd visit && ./mvnw
cd petclinic && ./mvnw 
```

## Production

### Start yours dependencies services:

#### To start the registry, run :
```
sudo docker compose -f petclinic/src/main/docker/consul.yml up -d
```

#### To start your databases microservices , run :
```
sudo docker compose -f petclinic/src/main/docker/postgresql.yml up -d
sudo docker compose -f customer/src/main/docker/postgresql.yml up -d
sudo docker compose -f vet/src/main/docker/postgresql.yml up -d
sudo docker compose -f visit/src/main/docker/postgresql.yml up -d
```

#### To start yours application microservices, run:
```
cd customer && ./mvnw -Pprod
cd vet && ./mvnw -Pprod
cd visit && ./mvnw -Pprod
cd petclinic && ./mvnw -Pprod
```
