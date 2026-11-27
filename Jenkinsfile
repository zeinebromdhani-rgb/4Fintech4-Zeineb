pipeline {
    agent any
    options { skipDefaultCheckout(true) }
    parameters {
        string(name: 'IMAGE_NAME', defaultValue: 'zeinebromdhani_4fintech4_gestionprojets', description: 'Nom du dépôt Docker Hub en minuscules, sans identifiant.')
    }
    stages {
        stage('Checkout') {
            steps { checkout scm }
        }
        stage('Build') {
            steps {
                dir('backend') { sh 'sh mvnw -B clean package -DskipTests' }
            }
        }
        stage('Tests') {
            steps {
                dir('backend') { sh 'sh mvnw -B test' }
            }
            post {
                always { junit 'backend/target/surefire-reports/TEST-*.xml' }
            }
        }
        stage('Docker Build') {
            steps {
                sh 'docker build -t "gestionprojets-ci:$BUILD_TAG" .'
            }
        }
        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub', usernameVariable: 'DH_USER', passwordVariable: 'DH_TOKEN')]) {
                    sh '''
                        set -eu
                        set +x
                        export DOCKER_CONFIG="$(mktemp -d)"
                        trap 'rm -rf "$DOCKER_CONFIG"' EXIT
                        image="$DH_USER/$IMAGE_NAME:$BUILD_NUMBER"
                        printf '%s' "$DH_TOKEN" | docker login --username "$DH_USER" --password-stdin
                        docker tag "gestionprojets-ci:$BUILD_TAG" "$image"
                        docker push "$image"
                    '''
                }
            }
        }
    }
}
