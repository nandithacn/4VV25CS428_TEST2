pipeline{
  agent any
    environment{
      REGISTRY="localhost:5000"
      IMAGE_NAME="registry"
      DOCKER_CMD="C:/Program Files/Docker/Docker/resources/bin/docker.exe"
    }
  stages{
  
  stage("1.source code"){
  steps{
    checkout scm
  }
}
stage("2.Build & test"){
      steps{ 
        bat "C:/Users/STUDENT/AppData/Local/Programs/Python/Python313/python.exe app.py"
      }
  }
stage("3.build image"){ 
  steps{
    bat "$DOCKER_CMD} built -t ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} ."
  }
}
stage("4.push the image"){
  steps{
   bat "{DOCKER_CMD push ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}"
     bat "{DOCKER_CMD push ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}:latest"
  }
}
      }


       post {
        success {
            echo "Pipeline succeeded! Image ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} is available locally and in the registry."
        }
    }
}
    
