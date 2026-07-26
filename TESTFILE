pipeline{
  agent { label 'worker' }
  stages {
    stage('Branch test'){
      steps{
        echo "the branch is ${env.BRANCH_NAME}"
      }
    }
  }
}
