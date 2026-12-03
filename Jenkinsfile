
@Library('my-shared-library') _

pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                buildApp()
            }
        }

        stage('Test') {
            steps {
                testApp()
            }
        }

        stage('Deploy') {
            steps {
                deployApp()
            }
        }
    }

    post {
        success {
            notify('SUCCESS')
        }

        failure {
            notify('FAILURE')
        }

        always {
            echo 'Pipeline execution completed.'
        }
    }
}


// pipeline {
//     agent any

//     environment {
//         APP_NAME = 'maven-app'
//         APP_VERSION = '1.0'
//     }

//     options {
//         timestamps()
//         skipDefaultCheckout(true)
//     }

//     stages {
//         stage('Checkout') {
//             steps {
//                 checkout scm
//                 echo 'Source code checked out successfully'
//             }
//         }

//         stage('Build') {
//             steps {
//                 sh 'mvn clean compile'
//             }
//         }

//         stage('Test') {
//             steps {
//                 sh 'mvn test'
//             }
//         }

//         stage('Package') {
//             steps {
//                 sh 'mvn package'
//             }
//         }
//     }

//     post {
//         success {
//             echo 'Pipeline completed successfully!'
//         }
//         failure {
//             echo 'Pipeline failed. Check the console output.'
//         }
//         always {
//             echo 'Pipeline execution finished.'
//         }
//     }
// }



// pipeline {
//     agent any

//     tools {
//         // maven 'MAVEN_HOME'
//         maven 'MAVEN_HOME' // Make sure this matches your Jenkins global tool config
//     }

//     stages {
//         stage('Welcome Stage') {
//             steps {
//                 echo "Welcome to Pipeline"
//             }
//         }

//         stage('Maven Build') {
//             steps {
//                 bat 'mvn install'
//                 bat 'mvn clean install' // Includes test by default
//             }
//         }

//         stage('Run Tests') {
//             steps {
//                 echo "Running Unit Tests"
//                 // Optional: You can explicitly run 'mvn test' here
//                 bat 'mvn test'
//             }
//         }

//         stage('Publish Test Results') {
//             steps {
//                 junit 'target/surefire-reports/*.xml' // Standard JUnit report location for Maven
//             }
//         }

//         stage('Build Successs') {
//             steps {
//                 echo "Build Successful"
//             }
//         }
//     }
// }

// pipeline {
//     agent any
//
//     stages {
//
//         stage('Build') {
//             steps {
//                 echo "Building Maven Project"
//                 sh 'mvn clean package'
//             }
//         }
//
//         stage('Deploy to Dev') {
//             when {
//                 branch 'b1'
//             }
//             steps {
//                 echo "Deploying to Dev Environment"
//             }
//         }
//
//         stage('Deploy to Production') {
//             when {
//                 branch 'master'
//             }
//             steps {
//                 echo "Deploying to Production Environment"
//             }
//         }
//
//     }
// }
