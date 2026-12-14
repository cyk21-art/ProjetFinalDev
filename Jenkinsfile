pipeline {
    agent any

    environment {
        SUM_PY_PATH = 'C:/ProjetFinalDev/sum.py'
        DIR_PATH = 'C:/ProjetFinalDev'
        TEST_FILE_PATH = 'C:/ProjetFinalDev/test_variables.txt'
        IMAGE_NAME = 'projet-sum'
        DOCKER_REPO = 'cyk021/projet-sum'
    }

    stages {

        stage('Build') {
            steps {
                echo 'Construction de l image Docker'

                bat 'docker build -t %IMAGE_NAME% "%DIR_PATH%"'
            }
        }

        stage('Run') {
            steps {
                script {
                    echo 'Demarrage du conteneur Docker'

                    def output = bat(
                        script: '@docker run -d %IMAGE_NAME%',
                        returnStdout: true
                    )

                    env.CONTAINER_ID = output.trim()

                    if (!env.CONTAINER_ID ||
                        env.CONTAINER_ID == 'null') {
                        error 'Impossible de recuperer le conteneur'
                    }

                    echo "ID du conteneur : ${env.CONTAINER_ID}"

                    bat 'docker ps'
                }
            }
        }

        stage('Test') {
            steps {
                script {
                    def testLines = readFile(
                        env.TEST_FILE_PATH
                    ).readLines()

                    for (line in testLines) {

                        if (line.trim()) {

                            def vars = line.trim().split(/\s+/)

                            def arg1 = vars[0]
                            def arg2 = vars[1]
                            def expectedSum = vars[2].toDouble()

                            def output = bat(
                                script: "@docker exec ${env.CONTAINER_ID} python /app/sum.py ${arg1} ${arg2}",
                                returnStdout: true
                            )

                            def result = output.trim().toDouble()

                            if (Math.abs(result - expectedSum) < 0.000001) {

                                echo "TEST REUSSI : ${arg1} + ${arg2} = ${result}"

                            } else {

                                error "TEST ECHOUE : attendu ${expectedSum}, obtenu ${result}"
                            }
                        }
                    }
                }
            }
        }

        stage('Deploy') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_TOKEN'
                    )
                ]) {

                    echo 'Connexion a Docker Hub'

                    bat '''
                        @echo off
                        echo %DOCKER_TOKEN%| docker login -u "%DOCKER_USER%" --password-stdin
                    '''

                    echo 'Tag de l image Docker'

                    bat 'docker tag %IMAGE_NAME%:latest %DOCKER_REPO%:latest'

                    echo 'Publication sur Docker Hub'

                    bat 'docker push %DOCKER_REPO%:latest'
                }
            }
        }
    }

    post {
        always {
            script {
                if (env.CONTAINER_ID &&
                    env.CONTAINER_ID != 'null') {

                    echo 'Nettoyage du conteneur Docker'

                    bat(
                        script: "docker stop ${env.CONTAINER_ID}",
                        returnStatus: true
                    )

                    bat(
                        script: "docker rm -f ${env.CONTAINER_ID}",
                        returnStatus: true
                    )
                }

                bat(
                    script: 'docker logout',
                    returnStatus: true
                )
            }
        }

        success {
            echo 'PROJET EXECUTE AVEC SUCCES'
        }

        failure {
            echo 'ECHEC DU PIPELINE'
        }
    }
}