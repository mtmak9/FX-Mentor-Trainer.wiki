# Project Roadmap: AI Forex Mentor 🚀

This document outlines the development plan for the AI Forex Mentor application, divided into four logical phases. Each phase builds upon the previous one, leading us toward the final product.

---

## Phase 1: Bringing the Prototype to Life - Connecting Frontend to Backend

**Goal:** To make our beautiful frontend "talk" to the backend. We will replace simulated data with real communication within our local Docker environment.

* **Step 1.1: Launch the Full Docker Compose Environment**
    * **Task:** Run all services defined in the `docker-compose.yml` file (frontend, backend, redis, postgres).
    * **Outcome:** We will have frontend and backend containers running side-by-side.

* **Step 1.2: Implement WebSocket Connection**
    * **Task:** In the `TradingChart` component (`App.jsx`), we will establish a persistent WebSocket connection to our FastAPI backend at the `/ws` endpoint.
    * **Outcome:** The frontend will be able to send and receive messages from the backend in real-time.

* **Step 1.3: Replace Simulation with Real Communication**
    * **Task:** We will modify the logic:
        1. The frontend will still generate ticks (for now).
        2. Each new tick will be sent via WebSocket to the backend.
        3. The backend (as per the current `main.py` code) will process it through the model and send back a prediction.
        4. The `AiInsightPanel` will receive this prediction and display it dynamically (e.g., "AI Signal: BUY").
    * **Outcome:** We will create a fully interactive communication loop: **Frontend -> Backend -> AI Model -> Frontend**. You will see your application actually "thinking"!

---

## Phase 2: Building the Core - Data and AI Intelligence

**Goal:** To replace simulated market data with real data and build the foundation for advanced AI explanations.

* **Step 2.1: Implement Market Data Ingestor**
    * **Task:** We will enhance the backend with a service that connects to an external data provider (e.g., free ticks from **TrueFX** or a demo **OANDA** account) and starts fetching real market data.
    * **Outcome:** The backend will have access to a live, real-world market feed.

* **Step 2.2: Stream Data via Redis/Kafka**
    * **Task:** The fetched ticks will be published to **Redis Pub/Sub**. The FastAPI backend will subscribe to this channel and broadcast the ticks via WebSocket to all connected clients (frontends).
    * **Outcome:** The chart on the frontend will reflect **real price changes on the Forex market**, not a simulation.

* **Step 2.3: Store Data in TimescaleDB**
    * **Task:** We will create a separate worker service that aggregates ticks from Redis into OHLC format (1-minute, 5-minute, etc.) and saves them to the **TimescaleDB** database.
    * **Outcome:** We will start building a historical database, which is crucial for training models and historical analysis.

* **Step 2.4: Build the RAG System for AI Explanations**
    * **Task:** We will begin implementing the **RAG (Retrieval-Augmented Generation)** system. To start, we'll create a simple mechanism that, upon request ("Explain This Move"), fetches data about the last move, generates a prompt, sends it to the **OpenAI API**, and displays the response in the AI panel.
    * **Outcome:** The AI explanation feature will become functional, providing the first valuable insights to the user.

---

## Phase 3: Monetization and User Features

**Goal:** To transform the prototype into a product ready for users, with a payment system and personalization.

* **Step 3.1: Integrate Subscription Payments (Stripe)**
    * **Task:** We will implement a full subscription lifecycle using **Stripe Billing**. We'll create backend endpoints to generate checkout sessions and listen for Stripe webhooks to manage user access.
    * **Outcome:** The application will be ready to generate revenue. The "Upgrade" button will become fully functional.

* **Step 3.2: User Authentication System**
    * **Task:** We will add user registration and login functionality. We'll implement a system based on **JWT (JSON Web Tokens)**.
    * **Outcome:** Users will be able to have their own secure accounts.

* **Step 3.3: Personalization and User Dashboard**
    * **Task:** We will create new views in the application, such as a profile page where users can manage their subscription (via **Stripe Customer Portal**), change settings, and view their history.
    * **Outcome:** The application will become a personalized tool for each user.

---

## Phase 4: Deployment and Scaling (Production) ☁️

**Goal:** To deploy our fully functional application to production servers and prepare it to handle real user traffic.

* **Step 4.1: Finalize Production Configuration**
    * **Task:** We will prepare and test production-ready Docker images. We will configure environment variables and secrets (API keys) securely (e.g., using **AWS Secrets Manager**).
    * **Outcome:** The application will be ready for deployment.

* **Step 4.2: Deploy to a Server (MVP)**
    * **Task:** Initially, we will deploy the application to a simple VPS (e.g., DigitalOcean, AWS EC2) using our `docker-compose.yml` file. This is a quick and cost-effective way to get started.
    * **Outcome:** **Our application will be publicly available on the internet!**

* **Step 4.3: Automate CI/CD**
    * **Task:** We will set up **GitHub Actions** to automatically test, build Docker images, and deploy changes to the server after every push to the main branch.
    * **Outcome:** The process of deploying new features will become fast, secure, and automated.

* **Step 4.4: Migrate to Kubernetes (Future Scaling)**
    * **Task:** Once the application gains popularity, we will migrate from Docker Compose to **Kubernetes (e.g., AWS EKS)**. We will use the **Helm charts** and **Terraform** configurations prepared earlier.
    * **Outcome:** Our infrastructure will be fully scalable, fault-tolerant, and ready to handle thousands of concurrent users.