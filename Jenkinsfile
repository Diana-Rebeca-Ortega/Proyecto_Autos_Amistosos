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
                        $dockerCfg = "$env:WORKSPACE\\.docker-tmp"
                        New-Item -ItemType Directory -Force -Path $dockerCfg | Out-Null

                        $utf8NoBom = New-Object System.Text.UTF8Encoding($false)
                        $psi = New-Object System.Diagnostics.ProcessStartInfo
                        $psi.FileName = "docker"
                        $psi.Arguments = "--config `"$dockerCfg`" login -u $($env:DOCKER_USER.Trim()) --password-stdin"
                        $psi.RedirectStandardInput = $true
                        $psi.StandardInputEncoding = $utf8NoBom
                        $psi.UseShellExecute = $false

                        $proc = [System.Diagnostics.Process]::Start($psi)
                        $proc.StandardInput.Write($env:DOCKER_PASS.Trim())
                        $proc.StandardInput.Close()
                        $proc.WaitForExit()
                        if ($proc.ExitCode -ne 0) { throw "Docker login fallo con codigo $($proc.ExitCode)" }

                        docker --config "$dockerCfg" build -t dianaort/proyecto_autos_amistosos:latest .
                        docker --config "$dockerCfg" push dianaort/proyecto_autos_amistosos:latest
                    '''
                }
            }
            post {
                always {
                    powershell '''
                        $dockerCfg = "$env:WORKSPACE\\.docker-tmp"
                        if (Test-Path $dockerCfg) {
                            docker --config "$dockerCfg" logout 2>$null
                            Remove-Item -Recurse -Force $dockerCfg
                        }
                    '''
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