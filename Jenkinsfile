pipeline {
    agent {
        label 'slave2'
    }
    tools {
        maven 'maven'
    }
    environment {
        JAVA_HOME       = "/usr/lib/jvm/java-17-openjdk-amd64"
        PATH            = "${JAVA_HOME}/bin:${env.PATH}"
        DOCKER_CREDS = credentials('docker-hub-cred')
        IMAGE_NAME   = 'huzefa2612/banking-app'
        IMAGE_TAG    = "${BUILD_NUMBER}"
    }
    stages {
        stage('Code checkout') {
            steps {
                git branch: 'master',
                    credentialsId: 'banking-repo',
                    url: 'https://github.com/malvihuzefa8/banking-project.git'
            }
        }
        stage('Build the application') {
            steps {
                sh 'mvn clean package'
            }
        }
        stage('Docker image build') {
            steps {
                sh 'docker build -t ${IMAGE_NAME}:${IMAGE_TAG} .'
            }
        }
        stage('Push to docker hub') {
            steps {
                sh '''
                    echo "$DOCKER_CREDS_PSW" | docker login -u "$DOCKER_CREDS_USR" --password-stdin
                    docker push ${IMAGE_NAME}:${IMAGE_TAG}
                    docker logout
                '''
            }
        }
        stage('deploy to k8s') {
            sh "sed -i 's|image: .*|image: ${IMAGE_NAME}:${IMAGE_TAG}|g' bankingdeploy.yaml"
            steps {
               sshPublisher(publishers: [sshPublisherDesc(configName: 'Kubernates_master', transfers: [sshTransfer(cleanRemote: false, excludes: '', execCommand: 'kubectl apply -f bankingdeploy.yaml', execTimeout: 120000, flatten: false, makeEmptyDirs: false, noDefaultExcludes: false, patternSeparator: '[, ]+', remoteDirectory: '.', remoteDirectorySDF: false, removePrefix: '', sourceFiles: 'bankingdeploy.yaml')], usePromotionTimestamp: false, useWorkspaceInPromotion: false, verbose: false)])
            }
        }
        
    }
}
