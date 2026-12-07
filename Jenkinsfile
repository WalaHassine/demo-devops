
pipeline {
    // Exécuter le pipeline sur le seul nœud disponible : le conteneur Jenkins
    agent any

    options {
        timestamps()             // Heure devant chaque ligne du journal
        disableConcurrentBuilds() // Jamais deux builds en même temps sur une branche
    }

    // Variables disponibles dans toutes les étapes
    environment {
        IMAGE = 'beestore'
        TAG = "${BUILD_NUMBER}"  // Numéro du build fourni par Jenkins : 1, 2, 3...
    }

    stages {
        stage('Build') {
            steps {
                sh 'mvn -B clean compile'
            }
        }

        stage('Test') {
            steps {
                sh 'mvn -B verify' // Tests + rapport JaCoCo
            }

            post {
                // Publier les résultats même si un test échoue
                always {
                    junit 'target/surefire-reports/*.xml'
                }
            }
        }

        stage('SonarCloud') {
            // Lire l'identifiant SONAR_TOKEN depuis le coffre de Jenkins
            environment {
                SONAR_TOKEN = credentials('SONAR_TOKEN')
            }

            steps {
                sh '''
                    mvn -B sonar:sonar \
                        -Dsonar.host.url=https://sonarcloud.io \
                        -Dsonar.organization=Wala-Hassine \
                        -Dsonar.projectKey=Wala-Hassine_demo-devops \
                '''
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -f Dockerfile.multistage -t $IMAGE:$TAG .'
            }
        }

        stage('Docker Push') {
            when {
                branch 'main' // Étape ignorée sur les branches de TP
            }

            steps {
                // Lire les identifiants Docker Hub depuis le coffre Jenkins
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DH_USER',
                        passwordVariable: 'DH_TOKEN'
                    )
                ]) {
                    sh '''
                        echo "$DH_TOKEN" | docker login -u "$DH_USER" --password-stdin

                        docker tag $IMAGE:$TAG $DH_USER/$IMAGE:jenkins-$TAG

                        docker push $DH_USER/$IMAGE:jenkins-$TAG

                        docker logout
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Pipeline terminé avec succès'
        }

        failure {
            echo "Pipeline en échec : ouvrez le journal de l'étape en rouge"
        }
    }
}
