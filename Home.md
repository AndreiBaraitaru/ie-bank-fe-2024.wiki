Welcome to the IE-Bank-2024 Wiki

# 1. Introduction 
The project was initiated as part of the development for "IE Bank Corp". The main task was focusing on the enhancement and deployment of a bank account management system. The core objectives included:

* Adding a new feature to allow users to input their country when creating bank accounts.
* Deploying the system to a User Acceptance Testing (UAT) environment in Azure for further business analysis and testing.
* Implementing an automated infrastructure provisioning system using Azure Bicep templates.
* Establishing GitHub Actions (push, pull etc.) to automate the build, test, and deployment processes.
* The project comprises three key components: frontend, backend, and infrastructure. Each was developed and deployed following the GitHub Flow branching model, with proper unit testing and functional testing implemented to ensure system reliability. Below is a detailed breakdown of the technical aspects of the project and the deployment process.

# 2. Assumptions and Constraints
Assumptions:
* The project will be tested and evaluated within both Development (DEV) and UAT environments.
* Deployment automation is critical and will be facilitated through GitHub Actions.
* Azure will be the platform for hosting the frontend, backend, and database components, as well as managing application monitoring and scaling.
Constraints:
* The project operates within the limitations of Azure Free Tier, which restricts the available resources and region options.
* Deployments had to be configured to minimize costs while ensuring adequate performance for the UAT environment.

# 3. System Overview
The project is divided into three distinct components, each with its own set of technologies and implementation methods:

1. Frontend: Developed with Vue.js, the frontend provides an interface for users to interact with the bank account system. It allows for account creation, data input (including the newly added country field), and communication with the backend through API calls. The frontend is structured as a Single Page Application (SPA), built using Vue CLI for optimal modularity and scalability.

2. Backend: Built using Python Flask, the backend serves as the application’s API layer, handling all business logic for account creation, management, and querying. The Flask framework was chosen for its simplicity and ease of integration with SQLAlchemy, which was used as the ORM (Object Relational Mapper) to interact with the PostgreSQL database.

3. Infrastructure: The entire infrastructure was deployed and managed using Azure Bicep templates, which offer a declarative way to manage cloud resources. The infrastructure includes App Service Plans, Azure App Services for hosting the frontend and backend, and an Azure PostgreSQL Flexible Server for data storage.

# 4. GitHub Flow Strategy 
The GitHub Flow strategy played an integral role in maintaining the codebase and ensuring a smooth development-to-deployment pipeline. The strategy involved using branches for feature development, which were then merged into the main branch after being tested and reviewed.

Key Aspects:
Branching: Feature branches were used to isolate different development efforts. For example, the Test6 branch contained the most recent stable code for the frontend and backend.
Pull Requests: Before merging changes into the main branch, a pull request was created and reviewed to ensure no breaking changes were introduced. This was especially useful in catching issues early during code reviews and automated tests.
Merging: Once the pull requests were approved, the code was merged into main. This triggered the deployment workflows via GitHub Actions, ensuring an automated and consistent deployment process across environments.

# 5. Infrastructure Design and Deployment Process
Infrastructure as Code (IaC) was a core part of the project, and Azure Bicep was chosen for defining and automating the cloud infrastructure. This approach made it easy to version-control infrastructure and ensure that environments (DEV and UAT) were consistently deployed and managed (Made a lot of commits and deployments).

Key Resources Provisioned:
App Service Plans: The B1 Basic Service Plan was used to host both the frontend and backend apps. The service plan offers 1.75 GB of memory and a single virtual core, which is adequate for testing purposes.
Azure App Services: Two separate App Services were created to host the frontend and backend. Each App Service was associated with its respective App Service Plan.
PostgreSQL Database: An Azure PostgreSQL Flexible Server was deployed using Bicep to manage bank account data, including the newly introduced country field.
Application Insights: Integrated into both the frontend and backend for performance monitoring and logging. This allowed real-time insights into application behavior and health.
Azure Bicep Deployment Process:
Define Bicep Templates: A Bicep template was in the files to define all the necessary Azure resources, including App Service Plans, App Services, and the PostgreSQL Flexible Server.
GitHub Actions for Deployment: A GitHub Actions workflow was set up to deploy the Bicep templates to Azure. The workflow is triggered on each push to the main branch and automatically provisions or updates the resources in the respective environments (DEV or UAT).
Automated Rollbacks: If any deployment failed, GitHub Actions would automatically revert the changes, ensuring no partial deployments or broken states in the UAT environment.

System Infrastructure Diagram:
![image](https://github.com/user-attachments/assets/89917aaf-fc57-4e21-b16a-cbb19be8ccfb)


# 6. Frontend Implementation
The frontend was developed using Vue.js, chosen for its simplicity and ease of integration with backend APIs. The frontend is a Single Page Application (SPA), meaning it loads once and dynamically interacts with the backend without refreshing the page.

Key Features:
* Vue CLI was used to set up the project structure, allowing for modular components and efficient management of dependencies.
* Country Field Integration: The main addition to the frontend was the inclusion of a country field on the account creation form. The Vue components were updated to ensure this data was captured and sent via POST requests to the backend.
* API Communication: The frontend communicates with the backend using Axios for making HTTP requests. Each user input (such as the country field) is validated on the frontend before being sent to the backend for further processing.
* Frontend Build and Deployment:
* Local Development: During development, the application was served locally using npm run serve. This allowed for rapid iteration and testing of new features.
* Production Build: For deployment, the production build was created using npm run build --mode production. The resulting static files were then packaged and deployed to Azure App Services.
* GitHub Actions Workflow: The workflow automates the entire process—upon every commit to the main branch, the Vue.js app is built, and the static files are uploaded to Azure using the Azure Web Apps Deploy Action.

# 7. Backend Implementation
The backend was implemented using Python Flask, with SQLAlchemy used for database interactions. The backend exposes a set of RESTful API endpoints that the frontend communicates with to handle bank account creation, including the new country field.

Key Features:
* Flask Framework: Flask was chosen due to its lightweight nature and ease of setup. It serves the backend API and handles requests from the frontend.
* Database Interaction: The backend uses SQLAlchemy to manage database queries. Each new account, including the country field, is inserted into the PostgreSQL database using SQLAlchemy’s ORM capabilities.
* Input Validation: Before saving any data, the backend validates the inputs from the frontend, ensuring the country field and other account details meet the required formats.
* Unit Tests: pytest was used for unit testing the backend API, ensuring each endpoint behaves correctly when provided with valid and invalid input data.
* Backend Deployment Process:
* Flask App: The backend Flask app was containerized and deployed using Azure App Services, providing a scalable and reliable environment for running the API.
* PostgreSQL Database: The backend connects to the Azure PostgreSQL Flexible Server via SQLAlchemy. Database connection strings and credentials were securely stored in Azure Key Vault and injected into the app using environment variables.
* GitHub Actions Workflow: A CI/CD pipeline was set up using GitHub Actions to automate the deployment of the Flask app to Azure. On each commit to main, the pipeline runs tests, builds the application, and deploys it to Azure.

# 8. Deployment to Azure
Deployment involved multiple steps, including building, testing, and deploying both the frontend and backend to Azure App Services. The deployment process was fully automated using GitHub Actions workflows for both components.

Deployment Architecture:
* Frontend Deployment: The Vue.js frontend was deployed as static files hosted on Azure App Services.
* Frontend URL: [abaraitaru-fe-uat.azurewebsites.net](https://abaraitaru-fe-uat.azurewebsites.net/)
* Backend Deployment: The Flask API was deployed on a separate Azure App Service, with environment variables used to securely store database connection strings.
* Backend URL: [abaraitaru-be-uat.azurewebsites.net](https://abaraitaru-be-uat.azurewebsites.net/)
* Database Deployment: The PostgreSQL database was provisioned using Bicep templates, ensuring consistency

# 9. Lessons Learned
Debugging:
The deployment process highlighted the importance of rigorous debugging and testing. Several issues were identified and resolved during the deployment phase, especially when integrating the frontend with the backend. Most of the time, it was a matter of debugging until I solve the problems.

Git Branching:
Maintaining feature branches and merging them into the main branch through pull requests ensured that changes were properly reviewed and tested before deployment.

Bicep for Infrastructure:
Using Azure Bicep for infrastructure management provided a simple and effective way to automate the deployment of resources, reducing the risk of manual errors and improving the overall efficiency of the process.

# 10. Some Personal insights
This project offered valuable insights into developing a full-stack application, managing infrastructure, and automating deployment using GitHub Actions. Although there were challenges during the development and deployment processes, they provided an opportunity to improve problem-solving skills and gain a deeper understanding of cloud infrastructure management with Azure.

Repository Links:
Frontend: [GitHub Repository](https://github.com/AndreiBaraitaru/ie-bank-fe-2024)
Backend: [GitHub Repository](https://github.com/AndreiBaraitaru/ie-bank-be-2024)
Infrastructure: [GitHub Repository](https://github.com/AndreiBaraitaru/ie-bank-infra-2024)

# 11. System Modeling
Entity-Relationship Diagram (ERD):
The ERD visualizes the relationship between users, bank accounts, and transactions. The country field is a new attribute tied directly to each bank account.
![image](https://github.com/user-attachments/assets/554e0fa0-519e-4b80-9fca-9d4d2568f7bb)

Data Flow Diagram (DFD):
The DFD outlines the flow of data between the frontend, backend, and database, highlighting key interactions for account creation and data retrieval.

![image](https://github.com/user-attachments/assets/4c6c14f6-efad-449e-a489-b26c00828d27)


# 12. Release Strategy
The project followed a two-environment release strategy:

Development Environment: Used for active development and testing.
UAT Environment: Mimicked the production environment to enable user acceptance testing.
Workflows triggered deployment for each environment based on GitHub branch rules:

Development: Deployed on each commit to any branch.
UAT: Deployed only on pull requests and commits to the main branch.

# 13. Non-Functional Requirements
## 13.1 Security:
Basic authentication was implemented for the backend API, securing user data.

## 13.2 Availability and Reliability:
Azure App Services with auto-scaling ensures the system remains highly available.

## 13.3 Recoverability:
The PostgreSQL database is automatically backed up, ensuring data can be recovered in the event of failure.

## 13.4 Business Continuity:
Azure’s multi-region capabilities ensure business continuity, though only North Europe is used for now.

## 13.5 Cost Management:
Azure’s Free Tier was used to keep the project within budget, however, such a platform could've raised a large bank's expenses to as much as 55000$/month.

# 14. Software Quality Assurance
Unit Tests:
Each backend API method has corresponding unit tests using pytest to ensure correctness.

Functional Tests:
End-to-end tests were performed to ensure data flows correctly between the frontend and backend.

Monitoring:
Azure Application Insights was configured to monitor performance and track errors in real time.

# 15. Future Work
Some personal goals/improvements for the next stages include:

Increasing test coverage to handle more edge cases.
Optimizing database queries to improve performance.
Production deployment, ensuring stricter security and higher availability (something about security would be interesting).

# 16. Resources
Frontend Code: [GitHub Repository](https://github.com/AndreiBaraitaru/ie-bank-fe-2024)
Backend Code: [GitHub Repository](https://github.com/AndreiBaraitaru/ie-bank-be-2024)
Infrastructure Code: [GitHub Repository](https://github.com/AndreiBaraitaru/ie-bank-infra-2024)
Azure Frontend URL (UAT): [abaraitaru-fe-uat.azurewebsites.net](https://abaraitaru-fe-uat.azurewebsites.net/)
Azure Backend URL (UAT): [abaraitaru-be-uat.azurewebsites.net](https://abaraitaru-be-uat.azurewebsites.net/)
Deployment pictures: https://imgur.com/a/ehirWeW

# 17. Conclusion
The project provided extensive experience in DevOps, including cloud deployment, infrastructure automation, and code integration. It was a good dive into more modern tools such as GitHub Actions and Azure Bicep, which streamlined the workflow and overall got me understand that it's highly important as a programmer to be able to manage code efficiently and deploy scalable systems in the cloud.

Thank you for exploring this project, and f