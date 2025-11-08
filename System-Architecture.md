### Application Features & Technologies

| Feature | Primary Technologies |
| :--- | :--- |
| **User Authentication & Profiles** | * `auth-service` (Spring Boot) <br> * `user-service` (Spring Boot) <br> * Spring Security with JWT <br> * PostgreSQL |
| **Product Management (CRUD)** | * `product-service` (Spring Boot) <br> * PostgreSQL <br> * AWS S3 (for image storage) |
| **Order & Payment System** | * `order-service` (Spring Boot) <br> * PostgreSQL <br> * (Simulated COD / Bank Transfer) |
| **Live Bidding System** | * `bid-service` (Spring Boot) <br> * PostgreSQL <br> * WebSockets (for live updates) |
| **Reverse Marketplace (Buyer Requests)**| * `request-service` (Spring Boot) <br> * PostgreSQL |
| **Delivery Cost Calculation** | * `delivery-service` (Spring Boot) <br> * Google Maps Distance Matrix API or Haversine formula |
| **Ratings, Reviews & Q&A** | * `review-service` (Spring Boot) <br> * PostgreSQL or MongoDB |
| **Dashboards & Analytics** | * `analytics-service` (Spring Boot) <br> * Chart.js or Recharts (Frontend) <br> * Timeseries Database (TimescaleDB / ClickHouse) |
| **AI Price Prediction** | * `ai-service` (Python) <br> * Flask / FastAPI <br> * Scikit-learn / TensorFlow (Regression Model) |
| **AI Crop Recommendation** | * `ai-service` (Python) <br> * Python ML Models <br> * OpenWeather API / Sensor Data |
| **Sensor Data Ingestion** | * `sensor-service` (Spring Boot) <br> * MQTT or AWS IoT Core <br> * TimescaleDB or MongoDB |
| **Notifications & Chat** | * `notification-service` (Spring Boot) <br> * `chat-service` (implied) <br> * AWS SNS / SES / WebSockets |
| **Admin Panel** | * `gateway/admin-ui` <br> * React / Frontend Framework |

---

### Core Infrastructure & DevOps

| Component | Technology |
| :--- | :--- |
| **Service Architecture** | Microservices |
| **API Gateway** | Spring Cloud Gateway (or Zuul) |
| **Containerization** | Docker |
| **Orchestration** | Kubernetes (AWS EKS) |
| **Primary Database** | PostgreSQL |
| **Caching** | Redis |
| **File Storage** | AWS S3 |
| **CI/CD Pipeline** | GitHub Actions |
| **Container Registry** | AWS ECR |
| **Monitoring** | Prometheus + Grafana |