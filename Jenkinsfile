pipeline {
      agent any
      stages {
         stage ('Build') {
          steps {
             sh '''cd $WORKSPACE
                   docker build -t reactjs/react22v${BUILD_NUMBER} .'''          
           }
		 }
           stage('push ECR'){
            steps {
                sh '''
		aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin 881746719464.dkr.ecr.us-east-1.amazonaws.com
           		    
	        docker tag reactjs/react22:v${BUILD_NUMBER} 881746719464.dkr.ecr.us-east-1.amazonaws.com/reactjs/react22:v${BUILD_NUMBER}
                docker push 881746719464.dkr.ecr.us-east-1.amazonaws.com/reactjs/react22:v${BUILD_NUMBER}
       '''
            }
          }
          }
        }
