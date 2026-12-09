pipeline {
    agent any

    // prueba
    stages {
        stage('Instalar Dependencias') {
            steps {
                bat 'npm install'
            }
        }

        stage('Ejecutar Pruebas Automatizadas') {
            steps {
                bat 'npm test'
            }
        }

        stage('Análisis de Código (SonarQube)') {
            steps {
                echo 'Ejecutando escaneo seguro con SonarQube...'
                withCredentials([string(credentialsId: 'sonarkube', variable: 'SONAR_TOKEN')]) {
                    bat 'npx sonarqube-scanner -Dsonar.host.url=http://localhost:9000 -Dsonar.token=%SONAR_TOKEN%'
                }
            }
        }

       stage('Build & Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'DockerHub_Jenkins',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    powershell '''
                        $ErrorActionPreference = "Stop"
                        Write-Host "Usuario: '$env:DOCKER_USER' | Longitud pass: $($env:DOCKER_PASS.Length)"
                        $env:DOCKER_PASS | docker login -u $env:DOCKER_USER --password-stdin
                        docker build -t dianaort/proyecto_autos_amistosos:latest .
                        docker push dianaort/proyecto_autos_amistosos:latest
                    '''
                }
            }
            post {
                always {
                    powershell 'docker logout'
                }
            }
        }

        stage('Despliegue Continuo (Render)') {
            steps {
                echo 'Pruebas, análisis y push aprobados. Disparando despliegue en Render...'
                withCredentials([string(credentialsId: 'render-deploy-hook', variable: 'RENDER_HOOK_URL')]) {
                    bat 'curl -fsSL -X POST "%RENDER_HOOK_URL%"'
                }
            }
        }
    }

    post {
        success {
            echo '¡Pipeline completo: dependencias, pruebas, SonarQube, Docker Hub y Render ejecutados con éxito!'
            slackSend(
                color: 'good',
                channel: '#autos-amistosos',
                message: "✅ *Autos Amistosos* — Build #${env.BUILD_NUMBER} en *SUCCESS* (${env.GIT_BRANCH ?: 'main'})."
            )
        }
        failure {
            echo 'El pipeline falló en alguna etapa. Se canceló o detuvo el flujo.'
            slackSend(
                color: 'danger',
                channel: '#autos-amistosos',
                message: "❌ *Autos Amistosos* — Build #${env.BUILD_NUMBER} *FALLÓ* (${env.GIT_BRANCH ?: 'main'}). Revisa la consola de Jenkins."
            )
        }
    }
}