pipeline {
  agent any

  triggers {
    pollSCM('H/5 * * * *') // auto-trigger via polling (every ~5 mins)
  }

  stages {
    stage('Build') {
      steps {
        echo 'Task: Compile/package the app'
        echo 'Tool: Maven (alt: Gradle/NPM)'
      }
    }
    stage('Unit & Integration Tests') {
      steps {
        echo 'Task: Run unit + integration tests'
        echo 'Tool: JUnit (Java) / Jest+Supertest (Node)'
      }
    }
    stage('Code Analysis') {
      steps {
        echo 'Task: Static code quality analysis'
        echo 'Tool: SonarQube/SonarCloud or ESLint (for JS)'
      }
    }
    stage('Security Scan') {
      steps {
        echo 'Task: Scan dependencies & code for vulns'
        echo 'Tool: OWASP Dependency-Check / Snyk / npm audit'
      }
    }
    stage('Deploy to Staging') {
      steps {
        echo 'Task: Deploy to a staging server (e.g., EC2/Docker)'
        echo 'Tool: SSH/Ansible/Docker Compose'
      }
    }
    stage('Integration Tests on Staging') {
      steps {
        echo 'Task: Run tests against staging environment'
        echo 'Tool: Postman/Newman, Cypress, Jest API tests'
      }
    }
    stage('Deploy to Production') {
      steps {
        echo 'Task: Deploy to production (e.g., EC2/Docker)'
        echo 'Tool: SSH/Ansible/Docker/ArgoCD (if k8s)'
      }
    }
  }
}




