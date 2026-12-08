
pipeline {
    agent any

    stages {
        stage('Unauthorized Access Test') {
            steps {
                script {
                    def configuration = [
                        vaultUrl: 'http://127.0.0.1:8200',
                        vaultCredentialId: 'vault-approle',
                        engineVersion: 2
                    ]

                    def secrets = [
                        [
                            path: 'secret/admin',
                            engineVersion: 2,
                            secretValues: [
                                [envVar: 'ADMIN_PASSWORD',
                                 vaultKey: 'password']
                            ]
                        ]
                    ]

                    withVault([
                        configuration: configuration,
                        vaultSecrets: secrets
                    ]) {
                        echo "Unexpected: Access granted"
                    }
                }
            }
        }
    }
}
