pipeline {
    agent any
    
    stages {
        stage('Build + Tests + Sécurité') {
            steps {
                sh '''
                    echo "=== Création de l'environnement virtuel ==="
                    python3 -m venv venv
                    
                    echo "=== Activation et mise à jour de pip ==="
                    venv/bin/pip install --upgrade pip
                    
                    echo "=== Installation des dépendances ==="
                    if [ -f requirements.txt ]; then
                        venv/bin/pip install -r requirements.txt
                    else
                        echo "Pas de requirements.txt trouvé"
                    fi
                    
                    echo "=== Installation des outils de test et sécurité ==="
                    venv/bin/pip install pytest bandit safety
                    
                    echo "=== 🧪 TESTS UNITAIRES ==="
                    venv/bin/pytest tests/ -v --tb=short
                    
                    echo "=== 🔒 SCAN DE SÉCURITÉ DU CODE (Bandit) ==="
                    venv/bin/bandit -r src/ -ll
                    
                    echo "=== 📦 SCAN DES VULNÉRABILITÉS (Safety) ==="
                    venv/bin/safety check
                    
                    echo "✅ Tous les tests sont passés avec succès !"
                '''
            }
        }
        
        stage('Nettoyage') {
            steps {
                echo '🧹 Nettoyage de l\'environnement...'
                sh 'rm -rf venv'
            }
        }
    }
    
    post {
        success {
            echo '🎉 Pipeline exécuté avec succès !'
        }
        failure {
            echo '❌ Pipeline échoué ! Vérifiez les logs ci-dessus.'
        }
    }
}
