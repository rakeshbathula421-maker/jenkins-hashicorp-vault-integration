
pipeline {
    agent any

    stages {
        stage('Retrieve Vault Secrets') {
            steps {
                script {
                    def configuration = [
                        vaultUrl: 'http://127.0.0.1:8200',
                        vaultCredentialId: 'vault-approle',
                        engineVersion: 2
                    ]

                    def secrets = [
                        [
                            path: 'secret/jenkins',
                            engineVersion: 2,
                            secretValues: [
                                [envVar: 'DB_USERNAME', vaultKey: 'username'],
                                [envVar: 'DB_PASSWORD', vaultKey: 'password'],
                                [envVar: 'API_KEY', vaultKey: 'api_key']
                            ]
                        ]
                    ]

                    withVault([
                        configuration: configuration,
                        vaultSecrets: secrets
                    ]) {
                        sh '''
                            set +x
                            test -n "$DB_USERNAME"
                            test -n "$DB_PASSWORD"
                            test -n "$API_KEY"

                            echo "Secrets retrieved successfully"
                            echo "Vault integration successful"
                        '''
                    }
                }
            }
        }
    }
}
