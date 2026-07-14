# CI/CD Project

A Java-based Maven project with Docker containerization and CI/CD pipeline using Jenkins and Ansible.

## Project Structure

```
├── Dockerfile           # Docker image configuration
├── jenkinsfile          # Jenkins CI/CD pipeline definition
├── pom.xml              # Parent Maven configuration
├── playbook/            # Ansible playbooks for infrastructure
│   ├── create_directory.yml
│   ├── create_pod_on_eks.yml
│   ├── dep_svc.yml
│   └── push_dockerhub.yml
├── server/              # Java server module
│   ├── pom.xml
│   └── src/
│       ├── main/
│       │   ├── java/com/example/Greeter.java
│       │   └── site/apt/index.apt
│       └── test/
│           └── java/com/example/TestGreeter.java
└── webapp/              # Web application module
    ├── pom.xml
    └── src/
        └── main/
            └── webapp/
                ├── index.jsp
                └── WEB-INF/web.xml
```

## Prerequisites

- Java 8+ (or as specified in pom.xml)
- Maven 3.6+
- Docker
- Jenkins (for CI/CD pipeline)
- Ansible (for infrastructure provisioning)
- Docker Hub account (for pushing images)

## Build Instructions

### Build with Maven

```bash
mvn clean package
```

### Build Modules Individually

```bash
# Build server module
mvn -f server/pom.xml clean package

# Build webapp module
mvn -f webapp/pom.xml clean package
```

## Docker Build & Push

### Build Docker Image

```bash
docker build -t your-registry/your-image:latest .
```

### Push to Docker Hub

```bash
docker push your-registry/your-image:latest
```

Or use the provided Ansible playbook:

```bash
ansible-playbook playbook/push_dockerhub.yml
```

## CI/CD Pipeline

The `jenkinsfile` defines the automated CI/CD pipeline which includes:
- Building the application with Maven
- Running tests
- Building Docker images
- Pushing to Docker Hub
- Deploying to EKS (Elastic Kubernetes Service)

### Ansible Playbooks

- **create_directory.yml** - Create necessary directories
- **create_pod_on_eks.yml** - Deploy pod to EKS cluster
- **dep_svc.yml** - Deploy services
- **push_dockerhub.yml** - Push Docker image to Docker Hub

## Running Locally

```bash
# Build all modules
mvn clean package

# Run tests
mvn test
```

## Contributing

1. Update the appropriate `pom.xml` files
2. Ensure all tests pass: `mvn test`
3. Commit changes and push to trigger Jenkins pipeline

## Deployment

Deployment is automated through the Jenkins pipeline and Ansible playbooks. Configuration can be customized in the playbook YAML files.

## License

[Add your license information here]

## Support

For issues or questions, please refer to the Jenkins logs or contact the DevOps team.
