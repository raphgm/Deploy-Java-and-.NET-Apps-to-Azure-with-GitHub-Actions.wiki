Welcome to the Deploy-Java-and-.NET-Apps-to-Azure-with-GitHub-Actions wiki!


## Project Overview  
This project demonstrates deploying a **Java Spring Boot React Application** and a **.NET Application** using **Azure App Service**, **Docker**, and **GitHub Actions** for CI/CD.  

### **Repositories**
1. **[[Spring Boot React Example](https://github.com/%3Cyour-username%3E/spring-boot-react-example)](https://github.com/<your-username>/spring-boot-react-example)**  
   - Backend: Spring Boot (Java).  
   - Frontend: React.  
   - Database: Azure SQL Database (previously in-memory).  

2. **[[.NET App Example](https://github.com/%3Cyour-username%3E/dotnet-app-example)](https://github.com/<your-username>/dotnet-app-example)**  
   - .NET Core application with Docker support.  

---

# **Setup**

## Prerequisites  
- **Azure Subscription** for deploying cloud resources.  
- **Docker** for containerization ([[Install Docker](https://docs.docker.com/get-docker/)](https://docs.docker.com/get-docker/)).  
- **Azure CLI** for managing Azure resources ([[Install Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli)](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli)).  
- **GitHub Account** for source control and CI/CD pipelines.  

---

# **[Spring Boot React Example](https://github.com/%3Cyour-username%3E/spring-boot-react-example)**

### **Repository Link**
[Spring Boot React Example](https://github.com/<your-username>/spring-boot-react-example)

### **Application Structure**
- **Backend**: Spring Boot (Java).  
- **Frontend**: React.  

---

## Steps

### **1. Clone the Repository**
```bash
git clone https://github.com/<your-username>/spring-boot-react-example.git
cd spring-boot-react-example
```

### **2. Modify the Backend**
- Update the database configuration to use **Azure SQL Database**:
  ```properties
  spring.datasource.url=jdbc:sqlserver://<server-name>.database.windows.net:1433;database=<database-name>
  spring.datasource.username=<username>
  spring.datasource.password=<password>
  spring.datasource.driver-class-name=com.microsoft.sqlserver.jdbc.SQLServerDriver
  ```

### **3. Build and Push Docker Images**
- **Backend**:
  ```bash
  docker build -t <your-acr-name>.azurecr.io/backend:latest ./backend
  docker push <your-acr-name>.azurecr.io/backend:latest
  ```
- **Frontend**:
  ```bash
  docker build -t <your-acr-name>.azurecr.io/frontend:latest ./frontend
  docker push <your-acr-name>.azurecr.io/frontend:latest
  ```

### **4. Deploy Using Azure App Service**
1. Create **Azure App Services**:
   - Backend:
     ```bash
     az webapp create --resource-group app-service-deployment --plan backend-plan --name backend-app --deployment-container-image-name <your-acr-name>.azurecr.io/backend:latest
     ```
   - Frontend:
     ```bash
     az webapp create --resource-group app-service-deployment --plan frontend-plan --name frontend-app --deployment-container-image-name <your-acr-name>.azurecr.io/frontend:latest
     ```
2. Configure environment variables for backend App Service:
   - Add `DB_USERNAME` and `DB_PASSWORD`.

---

# **[.NET App Example](https://github.com/%3Cyour-username%3E/dotnet-app-example)**

### **Repository Link**
[.NET App Example](https://github.com/<your-username>/dotnet-app-example)

---

### **1. Clone the Repository**
```bash
git clone https://github.com/<your-username>/dotnet-app-example.git
cd dotnet-app-example
```

### **2. Create a Dockerfile**
Ensure the project contains a `Dockerfile`:
```dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:6.0 AS base
WORKDIR /app
EXPOSE 80

FROM mcr.microsoft.com/dotnet/sdk:6.0 AS build
WORKDIR /src
COPY . .
RUN dotnet restore
RUN dotnet build -c Release -o /app/build

FROM build AS publish
RUN dotnet publish -c Release -o /app/publish

FROM base AS final
WORKDIR /app
COPY --from=publish /app/publish .
ENTRYPOINT ["dotnet", "YourApp.dll"]
```

### **3. Build and Push Docker Image**
```bash
docker build -t <your-acr-name>.azurecr.io/dotnet-app:latest .
docker push <your-acr-name>.azurecr.io/dotnet-app:latest
```

### **4. Deploy Using Azure App Service**
Create an App Service for the .NET application:
```bash
az webapp create --resource-group app-service-deployment --plan dotnet-plan --name dotnet-app --deployment-container-image-name <your-acr-name>.azurecr.io/dotnet-app:latest
```

---

# **GitHub Actions**

### **CI/CD Workflow Files**
Each repository contains workflow YAML files for automating builds and deployments:  

#### **Backend Workflow**
- Triggers: Code changes in the backend directory.  
- Tasks: Build, Dockerize, and push the image to ACR.  

#### **Frontend Workflow**
- Triggers: Code changes in the frontend directory.  
- Tasks: Build, Dockerize, and push the image to ACR.  

#### **.NET Workflow**
- Triggers: Code changes in the .NET repository.  
- Tasks: Restore, build, test, Dockerize, and push the image to ACR.  

Refer to the respective repositories for detailed workflow configurations:  
- [[Spring Boot React Example Workflows](https://github.com/%3Cyour-username%3E/spring-boot-react-example/tree/main/.github/workflows)](https://github.com/<your-username>/spring-boot-react-example/tree/main/.github/workflows)  
- [[.NET App Example Workflows](https://github.com/%3Cyour-username%3E/dotnet-app-example/tree/main/.github/workflows)](https://github.com/<your-username>/dotnet-app-example/tree/main/.github/workflows)

---

# **Resources**
- [[Azure CLI Documentation](https://learn.microsoft.com/en-us/cli/azure/)](https://learn.microsoft.com/en-us/cli/azure/)  
- [[Docker Documentation](https://docs.docker.com/)](https://docs.docker.com/)  
- [[Azure App Service Overview](https://learn.microsoft.com/en-us/azure/app-service/)](https://learn.microsoft.com/en-us/azure/app-service/)  
- [[GitHub Actions Documentation](https://docs.github.com/en/actions)](https://docs.github.com/en/actions)  

--- 

