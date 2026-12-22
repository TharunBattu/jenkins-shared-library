@Library("jenkins-shared-library") _
import Example
pipeline {
    agent any
    stages {
        stage ('Library'){
            steps {
                sayHello()
            }
            
        }
        
        stage ('Library-2'){
            steps {
                script{
                    logger.info("DB record Found with give reference ID")
                logger.debug()
                try{
                    throw new Exception("Sample exception");
                }
                catch(e){
                    logger.error(e)
                }
                
                }
                
            }
        }
        
        stage('class') {
            steps {
                script{
                    def obj = new Example(this)
                obj.sayHello()
                }
                
            }
        }
        
        stage('templates'){
            steps{
                script {
                    def template = libraryResource("script.sh")
                    writeFile(file: 'script.sh', text: template)
                    sh 'chmod +x script.sh'
                    sh './script.sh'
                }
            }
        }
    }
}
