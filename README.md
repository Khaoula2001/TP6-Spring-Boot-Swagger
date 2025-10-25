### TP 6 — Spring Boot & Swagger 


---

### 1) Objectif du TP
- Mettre en place une petite API REST de gestion des étudiants.
- Documenter et tester les endpoints avec Swagger UI et Postman.
- Vérifier les résultats (captures d’écran) et conclure.

---

### 2) Outils utilisés
- Java 17 — Spring Boot 3 (Web, Data JPA)
- MySQL 8
- Swagger/OpenAPI (springdoc-openapi)
- Maven
- Postman, phpMyAdmin

---

### 3) Mise en place rapide
1. Créer une base MySQL (ex: `studentdb`).
2. Configurer `src/main/resources/application.properties` (URL, user, password).
3. Lancer l’appli (IDE ou `mvn spring-boot:run`).
4. Ouvrir Swagger UI: http://localhost:8080/swagger-ui/index.html

Démarrage (IDE):

![Run startup](screens/run-startup.png)

---

### 4) Déroulement et résultats (avec captures)

- Vue d’ensemble Swagger (endpoints disponibles):

  ![Swagger overview](screens/2025-10-24_09h31_06.png)

- Création d’un étudiant — `POST /students/save`:

  ![Postman save](screens/2025-10-24_09h10_24.png)

- Liste de tous les étudiants — `GET /students/all` (Swagger puis Postman):

  ![Swagger all](screens/2025-10-24_09h52_02.png)

  ![Postman all](screens/2025-10-24_09h11_53.png)

- Nombre total d’étudiants — `GET /students/count` (Swagger puis Postman):

  ![Swagger count](screens/2025-10-24_09h50_22.png)

  ![Postman count](screens/2025-10-24_09h17_54.png)

- Groupement par année de naissance — `GET /students/byYear` (Swagger puis Postman):

  ![Swagger byYear](screens/2025-10-24_09h51_19.png)

  ![Postman byYear](screens/2025-10-24_09h22_38.png)

- Suppression par id — `DELETE /students/delete/{id}` (Swagger puis Postman):

  ![Swagger delete](screens/2025-10-24_09h52_51.png)

  ![Postman delete](screens/2025-10-24_09h13_47.png)

---

### 5) État de la base (après opérations)

Table `student` (phpMyAdmin):

![phpMyAdmin table](screens/2025-10-24_09h24_33.png)

---

### 6) Tests

Exécution des tests côté IDE: tous OK.

![Tests OK](screens/2025-10-24_09h26_39.png)

---

### 7) Conclusion
- Les endpoints fonctionnent comme attendu (création, lecture, suppression, comptage, agrégation par année).
- La documentation Swagger facilite l’essai des API.
- Postman confirme les mêmes résultats.
- La base et les tests valident le bon comportement général.
