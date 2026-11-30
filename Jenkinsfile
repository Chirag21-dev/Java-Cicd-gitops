pipeline {
    agent any
    environment {
          IMAGE_NAME = "bankappci"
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
                dir('Manifests'){
                    sh """
                    cat bankapp.yaml
                    sed -i "s|image: chiragks1/bankappci:.*|image: chiragks1/bankappci:${TAG}|g" bankapp.yaml

                    cat bankapp.yaml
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
                    git add Manifests/bankapp.yaml
                    git commit -m "Updated Deployment Manifest"
                    git push https://github.com/Chirag21-dev/bankapp-cd-pipeline.git 
                """
}
