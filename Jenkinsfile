pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
        timestamps()
        disableConcurrentBuilds()
        timeout(time: 30, unit: 'MINUTES')
    }

    tools {
        maven 'maven'
    }

    environment {
        COMPOSE_PROJECT_NAME = 'tp32'
        MAVEN_OPTS = '-Xmx512m'
        PATH = "C:\\Program Files\\Docker\\Docker\\resources\\bin;${env.PATH}"
    }

    triggers { githubPush() }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build & Test') {
            parallel {
                stage('Build Car') {
                    steps {
                        dir('car') {
                            bat 'call mvn -B clean verify'
                        }
                    }
                }
                stage('Build Client') {
                    steps {
                        dir('client') {
                            bat 'call mvn -B clean verify'
                        }
                    }
                }
                stage('Build Gateway') {
                    steps {
                        dir('gateway') {
                            bat 'call mvn -B clean verify'
                        }
                    }
                }
                stage('Build Eureka') {
                    steps {
                        dir('server_eureka') {
                            bat 'call mvn -B clean verify'
                        }
                    }
                }
            }
        }

        stage('SonarQube Analysis') {
            parallel {
                stage('Analyze Car') {
                    steps {
                        dir('car') {
                            withSonarQubeEnv('SonarQube-Car') {
                                withCredentials([file(credentialsId: 'sonarqube-token-file', variable: 'SONAR_TOKEN_FILE')]) {
                                    powershell '''
                                        $ErrorActionPreference = 'Stop'
                                        $t = (Get-Content -Raw $env:SONAR_TOKEN_FILE).Trim()
                                        $mvnArgs = @(
                                            '-B',
                                            'org.sonarsource.scanner.maven:sonar-maven-plugin:4.0.0.4121:sonar',
                                            '-Dsonar.qualitygate.wait=true',
                                            '-Dsonar.qualitygate.timeout=300',
                                            '-Dsonar.projectKey=car',
                                            '-Dsonar.projectName=car',
                                            "-Dsonar.host.url=$($env:SONAR_HOST_URL)",
                                            "-Dsonar.login=$t"
                                        )
                                        & mvn @mvnArgs
                                        if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
                                    '''
                                }
                            }
                        }
                    }
                }
                stage('Analyze Client') {
                    steps {
                        dir('client') {
                            withSonarQubeEnv('SonarQube-Client') {
                                withCredentials([file(credentialsId: 'sonarqube-token-file', variable: 'SONAR_TOKEN_FILE')]) {
                                    powershell '''
                                        $ErrorActionPreference = 'Stop'
                                        $t = (Get-Content -Raw $env:SONAR_TOKEN_FILE).Trim()
                                        $mvnArgs = @(
                                            '-B',
                                            'org.sonarsource.scanner.maven:sonar-maven-plugin:4.0.0.4121:sonar',
                                            '-Dsonar.qualitygate.wait=true',
                                            '-Dsonar.qualitygate.timeout=300',
                                            '-Dsonar.projectKey=client',
                                            '-Dsonar.projectName=client',
                                            "-Dsonar.host.url=$($env:SONAR_HOST_URL)",
                                            "-Dsonar.login=$t"
                                        )
                                        & mvn @mvnArgs
                                        if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
                                    '''
                                }
                            }
                        }
                    }
                }
            }
        }

        stage('Deploy Docker Compose') {
            steps {
                dir('deploy') {
                    bat '''
                        if not exist .env exit /b 1
                        docker compose up -d --build
                    '''
                }
            }
        }

        stage('Verify Services Availability') {
            steps {
                powershell '''
                    $checks = @(
                        @{ Name = 'Eureka';     Url = 'http://localhost:8761' },
                        @{ Name = 'Consul';     Url = 'http://localhost:8500/v1/status/leader' },
                        @{ Name = 'Client';     Url = 'http://localhost:8088/api/client' },
                        @{ Name = 'Car';        Url = 'http://localhost:8089/api/car' },
                        @{ Name = 'Gateway Car'; Url = 'http://localhost:8888/SERVICE-CAR/api/car' },
                        @{ Name = 'Gateway Client';    Url = 'http://localhost:8888/SERVICE-CLIENT/api/client' },
                        @{ Name = 'phpMyAdmin'; Url = 'http://localhost:8081' }
                    )
                    $deadline = (Get-Date).AddSeconds(180)
                    $pending = @($checks)
                    while ($pending.Count -gt 0 -and (Get-Date) -lt $deadline) {
                        $next = @()
                        foreach ($c in $pending) {
                            $code = (& curl.exe -s -o NUL -w '%{http_code}' --max-time 5 $c.Url)
                            if ($code -match '^(2|3)\\d\\d$') {
                                Write-Host "[OK] $($c.Name) -> $($c.Url) (HTTP $code)"
                            } else {
                                $next += $c
                            }
                        }
                        $pending = $next
                        if ($pending.Count -gt 0) {
                            Start-Sleep -Seconds 5
                        }
                    }
                    if ($pending.Count -gt 0) {
                        foreach ($c in $pending) {
                            Write-Host "[FAIL] $($c.Name) -> $($c.Url)"
                        }
                        exit 1
                    }
                    $registered = (Invoke-RestMethod -Headers @{Accept='application/json'} -Uri 'http://localhost:8761/eureka/apps').applications.application
                    foreach ($service in 'SERVICE-CAR','SERVICE-CLIENT','GATEWAY') {
                        $app = $registered | Where-Object name -eq $service
                        if ('UP' -notin $app.instance.status) { throw "Eureka: $service absent ou indisponible" }
                        Write-Host "Eureka: $service UP"
                    }
                '''
            }
        }

        stage('Final Summary') {
            steps {
                dir('deploy') {
                    bat 'docker compose ps'
                }
                echo '''
============================================================
  PIPELINE CI/CD MICROSERVICES - SUCCES
------------------------------------------------------------
  Eureka Server  : http://localhost:8761
  Consul UI      : http://localhost:8500
  API Gateway    : http://localhost:8888/SERVICE-CLIENT/api/client
  Client Service : http://localhost:8088/api/client
  Car Service    : http://localhost:8089/api/car
  phpMyAdmin     : http://localhost:8081
  SonarQube      : http://localhost:9999
============================================================
'''
            }
        }
    }

    post {
        always {
            junit allowEmptyResults: true, testResults: '**/target/surefire-reports/*.xml'
        }
        success {
            echo 'Pipeline termine avec succes : build, tests, analyses SonarQube et deploiement valides.'
        }
        failure {
            echo 'Echec du pipeline CI/CD : consultez les logs du stage en erreur.'
        }
    }
}
