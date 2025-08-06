pipeline {
    agent any

    environment {
        MSBUILD = '"C:\\Program Files\\Microsoft Visual Studio\\2022\\Community\\MSBuild\\Current\\Bin\\MSBuild.exe"'
        NUGET   = '"C:\\Tools\\nuget\\nuget.exe"'
    }

    stages {
        stage('Clone') {
            steps {
                echo 'Cloning source code'
                git branch: 'main', url: 'https://github.com/Qthanh074/git789.git'
            }
        }

        stage('Check project file') {
            steps {
                bat 'dir /s SNKRS.csproj'
            }
        }

        stage('Restore NuGet packages') {
            steps {
                bat "${env.NUGET} restore SNKRS.csproj"
            }
        }

        stage('Build') {
            steps {
                bat "${env.MSBUILD} SNKRS.csproj /p:Configuration=Release"
            }
        }
        }}