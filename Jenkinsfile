pipeline {
    agent any

    stages {
        stage('Generate Jobs') {
            steps {
                jobDsl(
                    targets: 'firstjob',
                    sandbox: true
                )
            }
        }
    }
}
