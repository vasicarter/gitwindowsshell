
pipeline {
    agent any

    stages {

        stage('Welcome') {
            steps {
                echo 'Welcome to Linux Jenkins Pipeline'
                echo 'Starting Linux System Monitoring'
            }
        }

        stage('System Information') {
            steps {
                echo 'Checking Linux System'
                sh 'hostname'
                sh 'whoami'
                sh 'date'
                sh 'uname -a'
                sh 'uptime'
            }
        }

        stage('CPU Information') {
            steps {
                echo 'Checking CPU Details'
                sh 'lscpu'
                sh 'nproc'
            }
        }

        stage('Memory Information') {
            steps {
                echo 'Checking RAM Usage'
                sh 'free -h'
            }
        }

        stage('Disk Information') {
            steps {
                echo 'Checking Disk Space'
                sh 'df -h'
                sh 'lsblk'
            }
        }

        stage('Process Information') {
            steps {
                echo 'Checking Running Processes'
                sh 'ps aux'
            }
        }

        stage('Network Information') {
            steps {
                echo 'Checking Network Configuration'
                sh 'ip addr'
                sh 'ip route'
            }
        }

        stage('File Operations') {
            steps {
                echo 'Creating a File'
                sh 'echo Hello Jenkins Linux > sample.txt'
                sh 'cat sample.txt'
                sh 'pwd'
                sh 'ls -l'
            }
        }

        stage('Build Complete') {
            steps {
                echo 'Linux Monitoring Completed Successfully'
            }
        }
    }

    post {
        success {
            echo 'Pipeline Status: SUCCESS'
        }

        failure {
            echo 'Pipeline Status: FAILED'
        }

        always {
            echo 'Jenkins Linux Pipeline Finished'
        }
    }
}
