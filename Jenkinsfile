pipeline {
    agent {
        docker {
            image 'unityci/editor:ubuntu-6000.1.13f1-windows-mono-3'
            args '-v $HOME/.unity-license:/root/.local/share/unity3d/Unity'
        }
    }

    stages {
        stage('Build') {
            steps {
                sh '''
                unity-editor \
                  -batchmode \
                  -nographics \
                  -projectPath . \
                  -executeMethod BuildScript.PerformBuild \
                  -quit
                '''
            }
        }
    }
}
