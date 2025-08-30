# LiftUp — SDG1 (No Poverty) Matching Platform

A professional-looking Java **Spring Boot + Thymeleaf + Bootstrap 5** web app that matches **donations** to **requests**, with reporting and an **array-based monthly metric** to meet academic rubrics.

## Features
- Register **Donors** and **Recipients**
- Create **Donations** & **Requests** across categories (FOOD, CLOTHES, BOOKS, CASH)
- **Auto-match** algorithm (greedy by category/quantity)
- **Dashboard** with donors/recipients count, tables, and **Monthly Matches** array display
- H2 file database (persists to `./data/liftup`)

## Run locally
```bash
mvn -v
mvn spring-boot:run
# then open http://localhost:8080
```

## Build an executable JAR
```bash
mvn -DskipTests clean package
java -jar target/liftup-1.0.0.jar
```

## Deploy free on Render
1. Push this project to GitHub.
2. Create a **Web Service** on Render, choose **Free** instance, connect the repo.  
   - Build command: `./mvnw -DskipTests clean package` (or `mvn -DskipTests clean package`)
   - Start command: `java -jar target/liftup-1.0.0.jar`
3. Add environment: none required (H2 DB path is local).  
4. Note: Free instances **spin down after 15 min of inactivity** and then **cold start** (~1 min). This is fine for demos.  

> Render docs: Free instances, limits & spin-down; and deploy flow. See links in main answer.

## Deploy (alternative) on Google Cloud Run (always-free quotas)
1. Build the container:
```bash
docker build -t gcr.io/PROJECT_ID/liftup:1 .
```
2. Push and deploy:
```bash
gcloud run deploy liftup --image gcr.io/PROJECT_ID/liftup:1 --platform managed --region asia-southeast1 --allow-unauthenticated
```
3. Cloud Run has **monthly free quotas** (requests/CPU/memory). Good for hobby/prototypes.

## Default URLs
- `/` Dashboard  
- `/users/new` create donor/recipient  
- `/donations/new`, `/requests/new`  
- `/h2-console` H2 DB console (JDBC URL: `jdbc:h2:file:./data/liftup`)

## Notes
- Swap to PostgreSQL later by changing `application.properties`.
- For a fancier UI, you can migrate to **Vaadin** or add charts (Chart.js).
