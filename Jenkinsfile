pipelineJob('First-Jenkins-Job') {
    description('My first job created using Job DSL')

    definition {
        cps {
            script('''
                pipeline {
                    agent any
                    stages {
                        stage('Hello') {
                            steps {
                                echo "Hello 12345"
                            }
                        }
                    }
                }
            ''')
            sandbox()
        }
    }
}
