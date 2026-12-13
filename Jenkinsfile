pipeline{
  agent any
  stages{
    stage('Checkout'){
      steps{
      checkout scm
    }
    }
    stage('Build'){
      steps{
      echo 'Compiling java application'
        bat 'javac App.java AppTest.java'
    }
    }
    stage('Test'){
      steps{
      echo 'Exceuting automated tests'
        bat 'java -cp . AppTest'
    }
    }
    stage('Run application'){
      steps{
      echo 'running java application'
        bat 'java -cp . App'
    }
    }
  }
  post{
    success{
      echo 'CI pipeline completed successfully'
    }
    failure{
      echo ' CI pipeline failed'

    }
  }}
  
    
    
    
