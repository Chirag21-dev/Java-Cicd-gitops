pipeline {
    agent any
    environment {
          IMAGE_NAME = "webapp"
          //RELEASE = "1.0.0"
          TAG = "${env.BUILD_NUMBER}"
          KUBE_NAMESPACE = "webapps"
    }

    /*parameters {
     password(name: 'PASSWD', defaultValue: '', description: 'Please Enter your Gitlab password or token')
     string(name: 'IMAGE_TAG', defaultValue: '1', description: 'Please Enter the Image Tag to Deploy?')
     //choice(name:'environment', choices: ['functional', 'integration', 'regression', 'uat', 'release' ] ,description: 'select where need to deploy')
    }*/

    stages {
         stage("Cleanup Workspace") {
             steps {
                cleanWs()
             }
         }
         stage("Checkout from SCM") {
             steps {
                     git branch: 'main', credentialsId: 'git', url: 'https://github.com/Chirag21-dev/Java-Cicd-gitops.git'
             }
         }
         stage("Update the Deployment Tags") {
            steps {
                dir('manifests'){
                    sh """
                    cat deployment.yml
                    sed -i "s|image: chiragks1/${IMAGE_NAME}:.*|image: chiragks1/${IMAGE_NAME}:${TAG}|g" deployment.yml

                    cat deployment.yml
                """
                }     
            }
         }
         stage("Push the changed deployment file to GitHub") {
            steps {
               withCredentials([gitUsernamePassword(credentialsId: 'git', gitToolName: 'Default')]) {
               sh """
                    git config --global user.name "chirag21-dev"
                    git config --global user.email "chiragks@gmail.com"
                    git add manifests/deployment.yml
                    git commit -m "Updated Deployment Manifest"
                    git push https://github.com/Chirag21-dev/Java-cicd-gitops.git 
                """
}
            }
         }

        stage('Deploy to Kind') {
        steps {
             withKubeConfig([
                    credentialsId: 'kind-cluster-token',
                    serverUrl: 'https://<KIND_EC2_PRIVATE_IP>:6443',
                    caCertificate: '<DECODED_CA_CERT_OR_SKIP_TLS>'
                ]) {
          sh '''
            kubectl config use-context kind-kind

            kubectl apply -f manifests/deployment.yml
            kubectl apply -f manifests/service.yml

            kubectl rollout restart deployment/webapp
            kubectl rollout status deployment/webapp
         '''
    }
}
    }
}
}
