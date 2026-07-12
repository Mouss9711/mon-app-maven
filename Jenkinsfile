pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo '=== ÉTAPE 1 : Récupération du code source ==='
            }
        }

        stage('Build') {
            steps {
                echo '=== ÉTAPE 2 : Compilation simulée ==='
                echo 'Build OK.'
            }
        }

        stage('Test') {
            steps {
                echo '=== ÉTAPE 3 : Lancement des tests ==='
                echo 'Tous les tests passent !'
            }
        }

        // Nouvelle étape ajoutée !
        stage('Deploy') {
            steps {
                echo '=== ÉTAPE 4 : Déploiement simulé de l application ==='
                echo 'Application déployée avec succès !'
            }
        }
    }
}
