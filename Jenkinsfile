@Library("my-library") _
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
    }
}
