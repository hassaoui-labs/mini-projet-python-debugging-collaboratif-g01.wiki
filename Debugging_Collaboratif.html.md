<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Wiki du Projet - Debugging Collaboratif Python</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.6;
            color: #333;
            max-width: 1200px;
            margin: 0 auto;
            padding: 20px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        }
        
        .container {
            background: white;
            border-radius: 15px;
            box-shadow: 0 20px 60px rgba(0,0,0,0.3);
            overflow: hidden;
            margin: 20px 0;
        }
        
        .header {
            background: linear-gradient(90deg, #4a6fa5, #2c3e50);
            color: white;
            padding: 40px;
            text-align: center;
        }
        
        .header h1 {
            font-size: 2.8rem;
            margin-bottom: 10px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
        }
        
        .header .subtitle {
            font-size: 1.2rem;
            opacity: 0.9;
            max-width: 800px;
            margin: 0 auto;
        }
        
        .nav {
            background: #f8f9fa;
            padding: 20px;
            border-bottom: 3px solid #4a6fa5;
            display: flex;
            justify-content: center;
            gap: 30px;
            flex-wrap: wrap;
        }
        
        .nav a {
            text-decoration: none;
            color: #4a6fa5;
            font-weight: 600;
            padding: 10px 20px;
            border-radius: 25px;
            transition: all 0.3s ease;
        }
        
        .nav a:hover {
            background: #4a6fa5;
            color: white;
            transform: translateY(-2px);
        }
        
        .content {
            padding: 40px;
        }
        
        .section {
            margin-bottom: 50px;
            animation: fadeIn 0.5s ease-out;
        }
        
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }
        
        .section-title {
            color: #2c3e50;
            border-bottom: 3px solid #4a6fa5;
            padding-bottom: 10px;
            margin-bottom: 25px;
            font-size: 1.8rem;
            display: flex;
            align-items: center;
            gap: 10px;
        }
        
        .section-title i {
            color: #4a6fa5;
        }
        
        .module-card {
            background: #f8f9fa;
            border-left: 5px solid #4a6fa5;
            padding: 25px;
            margin: 20px 0;
            border-radius: 10px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
            transition: transform 0.3s ease;
        }
        
        .module-card:hover {
            transform: translateX(10px);
        }
        
        .module-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 15px;
        }
        
        .module-name {
            font-size: 1.3rem;
            font-weight: 600;
            color: #2c3e50;
        }
        
        .module-author {
            background: #4a6fa5;
            color: white;
            padding: 5px 15px;
            border-radius: 20px;
            font-size: 0.9rem;
        }
        
        .features {
            list-style: none;
            margin: 15px 0;
        }
        
        .features li {
            padding: 8px 0;
            padding-left: 30px;
            position: relative;
        }
        
        .features li:before {
            content: "✓";
            color: #27ae60;
            position: absolute;
            left: 0;
            font-weight: bold;
        }
        
        .code-block {
            background: #2c3e50;
            color: #ecf0f1;
            padding: 20px;
            border-radius: 10px;
            margin: 20px 0;
            overflow-x: auto;
            font-family: 'Courier New', monospace;
            font-size: 0.9rem;
            line-height: 1.4;
        }
        
        .demo-section {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            padding: 40px;
            border-radius: 15px;
            color: white;
            margin: 30px 0;
        }
        
        .demo-title {
            text-align: center;
            margin-bottom: 30px;
            font-size: 1.5rem;
        }
        
        .demo-buttons {
            display: flex;
            gap: 20px;
            justify-content: center;
            flex-wrap: wrap;
            margin-top: 30px;
        }
        
        .btn {
            padding: 12px 30px;
            border: none;
            border-radius: 25px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
            font-size: 1rem;
        }
        
        .btn-primary {
            background: white;
            color: #764ba2;
        }
        
        .btn-primary:hover {
            background: #f8f9fa;
            transform: translateY(-3px);
            box-shadow: 0 10px 20px rgba(0,0,0,0.2);
        }
        
        .btn-secondary {
            background: rgba(255,255,255,0.2);
            color: white;
            border: 2px solid white;
        }
        
        .btn-secondary:hover {
            background: rgba(255,255,255,0.3);
            transform: translateY(-3px);
        }
        
        .team-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 25px;
            margin-top: 20px;
        }
        
        .team-member {
            background: white;
            border-radius: 15px;
            padding: 25px;
            text-align: center;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            transition: transform 0.3s ease;
        }
        
        .team-member:hover {
            transform: translateY(-10px);
        }
        
        .member-avatar {
            width: 100px;
            height: 100px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            border-radius: 50%;
            margin: 0 auto 20px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 2rem;
            font-weight: bold;
        }
        
        .member-name {
            font-size: 1.2rem;
            font-weight: 600;
            color: #2c3e50;
            margin-bottom: 5px;
        }
        
        .member-role {
            color: #4a6fa5;
            font-weight: 500;
            margin-bottom: 15px;
            font-size: 0.9rem;
        }
        
        .member-module {
            background: #f8f9fa;
            padding: 8px 15px;
            border-radius: 20px;
            font-size: 0.85rem;
            color: #666;
        }
        
        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 20px;
            margin: 30px 0;
        }
        
        .stat-card {
            background: white;
            padding: 25px;
            border-radius: 10px;
            text-align: center;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
            border-top: 5px solid #4a6fa5;
        }
        
        .stat-number {
            font-size: 2.5rem;
            font-weight: bold;
            color: #2c3e50;
            margin-bottom: 10px;
        }
        
        .stat-label {
            color: #666;
            font-size: 0.9rem;
        }
        
        .progress-section {
            margin: 30px 0;
        }
        
        .progress-bar {
            height: 10px;
            background: #e0e0e0;
            border-radius: 5px;
            overflow: hidden;
            margin: 15px 0;
        }
        
        .progress-fill {
            height: 100%;
            background: linear-gradient(90deg, #27ae60, #2ecc71);
            border-radius: 5px;
            transition: width 1s ease-in-out;
        }
        
        .progress-label {
            display: flex;
            justify-content: space-between;
            margin-bottom: 5px;
        }
        
        .footer {
            background: #2c3e50;
            color: white;
            padding: 40px;
            text-align: center;
            margin-top: 50px;
            border-radius: 0 0 15px 15px;
        }
        
        .footer-links {
            display: flex;
            justify-content: center;
            gap: 30px;
            margin: 20px 0;
            flex-wrap: wrap;
        }
        
        .footer-links a {
            color: #ecf0f1;
            text-decoration: none;
            transition: color 0.3s ease;
        }
        
        .footer-links a:hover {
            color: #667eea;
        }
        
        .update-info {
            background: rgba(255,255,255,0.1);
            padding: 15px;
            border-radius: 10px;
            margin-top: 20px;
            font-size: 0.9rem;
        }
        
        @media (max-width: 768px) {
            .content {
                padding: 20px;
            }
            
            .header {
                padding: 30px 20px;
            }
            
            .header h1 {
                font-size: 2rem;
            }
            
            .nav {
                flex-direction: column;
                gap: 10px;
                text-align: center;
            }
            
            .team-grid {
                grid-template-columns: 1fr;
            }
        }
    </style>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
</head>
<body>
    <div class="container">
        <!-- En-tête -->
        <div class="header">
            <h1><i class="fas fa-code"></i> Debugging Collaboratif Python</h1>
            <p class="subtitle">Une plateforme avancée pour l'exécution sécurisée, le débogage intelligent et la collaboration en temps réel sur du code Python</p>
        </div>

        <!-- Navigation -->
        <div class="nav">
            <a href="#presentation"><i class="fas fa-home"></i> Présentation</a>
            <a href="#modules"><i class="fas fa-cubes"></i> Modules</a>
            <a href="#equipe"><i class="fas fa-users"></i> Équipe</a>
            <a href="#progression"><i class="fas fa-chart-line"></i> Progression</a>
            <a href="#demonstration"><i class="fas fa-play-circle"></i> Démonstration</a>
            <a href="#installation"><i class="fas fa-download"></i> Installation</a>
            <a href="#documentation"><i class="fas fa-book"></i> Documentation</a>
        </div>

        <!-- Contenu principal -->
        <div class="content">
            <!-- Section Présentation -->
            <div class="section" id="presentation">
                <h2 class="section-title"><i class="fas fa-info-circle"></i> Présentation du Projet</h2>
                <p>Ce projet a été réalisé dans le cadre du Doctorat – Troisième Cycle, avec pour objectif de maîtriser les techniques de debugging avancé en Python et le travail collaboratif à l'aide des outils DevOps modernes.</p>
                
                <div class="stats-grid">
                    <div class="stat-card">
                        <div class="stat-number">4</div>
                        <div class="stat-label">Modules Principaux</div>
                    </div>
                    <div class="stat-card">
                        <div class="stat-number">100%</div>
                        <div class="stat-label">Progression</div>
                    </div>
                    <div class="stat-card">
                        <div class="stat-number">30+</div>
                        <div class="stat-label">Tests Unitaires</div>
                    </div>
                    <div class="stat-card">
                        <div class="stat-number">3</div>
                        <div class="stat-label">Technologies Clés</div>
                    </div>
                </div>
            </div>

            <!-- Section Modules -->
            <div class="section" id="modules">
                <h2 class="section-title"><i class="fas fa-cubes"></i> Architecture des Modules</h2>
                
                <div class="module-card">
                    <div class="module-header">
                        <div class="module-name">Module 1 : Moteur d'Exécution Sécurisé</div>
                        <div class="module-author">Sofiane</div>
                    </div>
                    <p>Exécution isolée de code Python avec gestion des ressources et capture des erreurs.</p>
                    <ul class="features">
                        <li>Timeout configurable et limite mémoire</li>
                        <li>Capture complète des outputs (stdout/stderr)</li>
                        <li>Historique des exécutions et statistiques</li>
                        <li>Validation syntaxique pré-exécution</li>
                        <li>Protection contre les boucles infinies</li>
                    </ul>
                    <div class="code-block">
// Exemple d'utilisation<br>
from src.execution_engine import ExecutionEngine<br>
<br>
engine = ExecutionEngine(timeout=10)<br>
result = engine.execute_code("print('Hello World')")<br>
if result['success']:<br>
&nbsp;&nbsp;&nbsp;&nbsp;print("✓ Exécution réussie!")
                    </div>
                </div>
                
                <div class="module-card">
                    <div class="module-header">
                        <div class="module-name">Module 2 : Debugging Avancé</div>
                        <div class="module-author">Ilyes</div>
                    </div>
                    <p>Analyse intelligente des erreurs avec suggestions de correction automatisées.</p>
                    <ul class="features">
                        <li>Détection automatique du type d'erreur</li>
                        <li>Base de connaissances des erreurs courantes</li>
                        <li>Suggestions pédagogiques de correction</li>
                        <li>Journalisation persistante des erreurs</li>
                        <li>Classification par sévérité (High/Medium)</li>
                    </ul>
                    <div class="code-block">
// Analyse d'une erreur<br>
from src.debugger import Debugger<br>
<br>
debugger = Debugger()<br>
analysis = debugger.analyze(result)<br>
print(f"Suggestion: {analysis['suggestion']}")
                    </div>
                </div>
                
                <div class="module-card">
                    <div class="module-header">
                        <div class="module-name">Module 3 : Collaboration Temps Réel</div>
                        <div class="module-author">Faiçal</div>
                    </div>
                    <p>Gestion des sessions collaboratives et traçabilité des corrections.</p>
                    <ul class="features">
                        <li>Enregistrement des collaborateurs par session</li>
                        <li>Journal d'audit "Qui a corrigé Quoi"</li>
                        <li>Rapports d'activité détaillés</li>
                        <li>Compatible VS Code Live Share</li>
                        <li>Suivi du temps de collaboration</li>
                    </ul>
                    <div class="code-block">
// Gestion collaborative<br>
from src.collaboration import CollaborationManager<br>
<br>
collab = CollaborationManager()<br>
collab.log_correction("Ilyes", "SyntaxError", "Ajout parenthèse")<br>
print(collab.format_collab_report())
                    </div>
                </div>
            </div>

            <!-- Section Équipe -->
            <div class="section" id="equipe">
                <h2 class="section-title"><i class="fas fa-users"></i> Notre Équipe</h2>
                
                <div class="team-grid">
                    <div class="team-member">
                        <div class="member-avatar">S</div>
                        <div class="member-name">Sofiane</div>
                        <div class="member-role">Expert Python & Sécurité</div>
                        <div class="member-module">Module 1 : Moteur d'Exécution</div>
                    </div>
                    
                    <div class="team-member">
                        <div class="member-avatar">I</div>
                        <div class="member-name">Ilyes</div>
                        <div class="member-role">Spécialiste Debugging</div>
                        <div class="member-module">Module 2 : Debugging Avancé</div>
                    </div>
                    
                    <div class="team-member">
                        <div class="member-avatar">F</div>
                        <div class="member-name">Faiçal</div>
                        <div class="member-role">Architecte Collaboration</div>
                        <div class="member-module">Module 3 : Collaboration</div>
                    </div>
                    
                    <div class="team-member">
                        <div class="member-avatar">A</div>
                        <div class="member-name">Abderrahmane</div>
                        <div class="member-role">Responsable Documentation</div>
                        <div class="member-module">Module 4 : Documentation & GitHub</div>
                    </div>
                </div>
            </div>

            <!-- Section Progression -->
            <div class="section" id="progression">
                <h2 class="section-title"><i class="fas fa-chart-line"></i> Progression du Projet</h2>
                
                <div class="progress-section">
                    <div class="progress-label">
                        <span>Moteur d'exécution</span>
                        <span>100%</span>
                    </div>
                    <div class="progress-bar">
                        <div class="progress-fill" style="width: 100%"></div>
                    </div>
                </div>
                
                <div class="progress-section">
                    <div class="progress-label">
                        <span>Module debugging</span>
                        <span>100%</span>
                    </div>
                    <div class="progress-bar">
                        <div class="progress-fill" style="width: 100%"></div>
                    </div>
                </div>
                
                <div class="progress-section">
                    <div class="progress-label">
                        <span>Collaboration</span>
                        <span>100%</span>
                    </div>
                    <div class="progress-bar">
                        <div class="progress-fill" style="width: 100%"></div>
                    </div>
                </div>
                
                <div class="progress-section">
                    <div class="progress-label">
                        <span>Documentation</span>
                        <span>100%</span>
                    </div>
                    <div class="progress-bar">
                        <div class="progress-fill" style="width: 100%"></div>
                    </div>
                </div>
                
                <div class="stats-grid">
                    <div class="stat-card">
                        <div class="stat-number">8</div>
                        <div class="stat-label">Tests Module 1</div>
                    </div>
                    <div class="stat-card">
                        <div class="stat-number">7</div>
                        <div class="stat-label">Types d'Erreurs Gérés</div>
                    </div>
                    <div class="stat-card">
                        <div class="stat-number">100%</div>
                        <div class="stat-label">Couverture Code</div>
                    </div>
                    <div class="stat-card">
                        <div class="stat-number">5</div>
                        <div class="stat-label">Exemples Complets</div>
                    </div>
                </div>
            </div>

            <!-- Section Démonstration -->
            <div class="demo-section" id="demonstration">
                <h2 class="demo-title"><i class="fas fa-play-circle"></i> Démonstration Interactive</h2>
                <p>Visualisez le flux complet d'exécution → débogage → collaboration :</p>
                
                <div class="code-block" style="background: rgba(0,0,0,0.7);">
// Workflow complet<br>
1. Exécution du code → Détection d'erreur<br>
2. Analyse par le debugger → Suggestions<br>
3. Enregistrement collaboratif → Historique<br>
4. Rapport final → Statistiques
                </div>
                
                <div class="demo-buttons">
                    <button class="btn btn-primary" onclick="runDemo()">
                        <i class="fas fa-play"></i> Lancer la Démo
                    </button>
                    <button class="btn btn-secondary" onclick="showCode()">
                        <i class="fas fa-code"></i> Voir le Code
                    </button>
                    <button class="btn btn-secondary" onclick="showReport()">
                        <i class="fas fa-chart-bar"></i> Générer Rapport
                    </button>
                </div>
                
                <div id="demo-output" style="margin-top: 30px; padding: 20px; background: rgba(255,255,255,0.1); border-radius: 10px; display: none;">
                    <!-- Résultat de la démo s'affichera ici -->
                </div>
            </div>

            <!-- Section Installation -->
            <div class="section" id="installation">
                <h2 class="section-title"><i class="fas fa-download"></i> Installation & Utilisation</h2>
                
                <div class="code-block">
# 1. Cloner le repository<br>
git clone https://github.com/[superviseur]/mini-projet-python-debugging-collaboratif-g01.git<br>
cd mini-projet-python-debugging-collaboratif-g01<br>
<br>
# 2. Créer un environnement virtuel<br>
python -m venv venv<br>
<br>
# 3. Activer l'environnement<br>
# Windows: venv\Scripts\activate<br>
# Linux/Mac: source venv/bin/activate<br>
<br>
# 4. Installer les dépendances<br>
pip install -r requirements.txt<br>
<br>
# 5. Lancer les tests<br>
pytest tests/ -v<br>
<br>
# 6. Exécuter la démonstration<br>
python examples/example_usage.py
                </div>
                
                <div class="module-card">
                    <div class="module-header">
                        <div class="module-name">Dépendances Principales</div>
                    </div>
                    <ul class="features">
                        <li><strong>psutil</strong> : Monitoring des ressources système</li>
                        <li><strong>loguru</strong> : Journalisation avancée</li>
                        <li><strong>pytest</strong> : Tests unitaires</li>
                        <li><strong>flake8</strong> : Vérification PEP 8</li>
                    </ul>
                </div>
            </div>

            <!-- Section Documentation -->
            <div class="section" id="documentation">
                <h2 class="section-title"><i class="fas fa-book"></i> Documentation</h2>
                
                <div class="module-card">
                    <div class="module-header">
                        <div class="module-name">Documentation Complète</div>
                    </div>
                    <ul class="features">
                        <li><a href="docs/execution_engine_doc.md" style="color: #4a6fa5;"><i class="fas fa-file-alt"></i> Moteur d'Exécution</a> - Guide complet avec exemples</li>
                        <li><a href="docs/debugger_doc.md" style="color: #4a6fa5;"><i class="fas fa-bug"></i> Module Debugging</a> - Base de connaissances des erreurs</li>
                        <li><a href="docs/collaboration_doc.md" style="color: #4a6fa5;"><i class="fas fa-users"></i> Collaboration</a> - Guide d'utilisation collaborative</li>
                        <li><a href="CONTRIBUTING.md" style="color: #4a6fa5;"><i class="fas fa-code-branch"></i> Guide de Contribution</a> - Workflow Git et conventions</li>
                        <li><a href="README.md" style="color: #4a6fa5;"><i class="fas fa-info-circle"></i> README Principal</a> - Vue d'ensemble du projet</li>
                    </ul>
                </div>
                
                <div class="module-card">
                    <div class="module-header">
                        <div class="module-name">Fichiers de Configuration</div>
                    </div>
                    <ul class="features">
                        <li><strong>.gitignore</strong> : Fichiers exclus du versioning</li>
                        <li><strong>requirements.txt</strong> : Dépendances Python</li>
                        <li><strong>pyproject.toml</strong> : Configuration du projet</li>
                        <li><strong>CONTRIBUTING.md</strong> : Standards de développement</li>
                    </ul>
                </div>
            </div>
        </div>

        <!-- Pied de page -->
        <div class="footer">
            <h3>Debugging Collaboratif Python - Groupe 01</h3>
            <p>Projet réalisé dans le cadre du Doctorat – Troisième Cycle</p>
            
            <div class="footer-links">
                <a href="#"><i class="fab fa-github"></i> GitHub Repository</a>
                <a href="#"><i class="fas fa-file-pdf"></i> Rapport PDF</a>
                <a href="#"><i class="fas fa-book"></i> Wiki Complet</a>
                <a href="#"><i class="fas fa-history"></i> Journal des Commits</a>
            </div>
            
            <div class="update-info">
                <p><i class="fas fa-sync-alt"></i> <strong>Dernière mise à jour :</strong> 07/02/2026</p>
                <p><i class="fas fa-user-edit"></i> <strong>Mise à jour par :</strong> Abderrahmane</p>
                <p><i class="fas fa-tag"></i> <strong>Version :</strong> 1.0.0 Stable</p>
            </div>
            
            <p style="margin-top: 30px; opacity: 0.8; font-size: 0.9rem;">
                © 2026 - Tous droits réservés. Projet académique à des fins pédagogiques.
            </p>
        </div>
    </div>

    <script>
        // Fonctions pour la démonstration interactive
        function runDemo() {
            const output = document.getElementById('demo-output');
            output.style.display = 'block';
            output.innerHTML = `
                <h4><i class="fas fa-spinner fa-spin"></i> Exécution de la démonstration...</h4>
                <div style="margin: 15px 0; padding: 15px; background: rgba(0,0,0,0.2); border-radius: 5px;">
                    <div style="display: flex; justify-content: space-between; margin-bottom: 10px;">
                        <span>Exécution du code...</span>
                        <span style="color: #2ecc71;">✓</span>
                    </div>
                    <div style="display: flex; justify-content: space-between; margin-bottom: 10px;">
                        <span>Analyse des erreurs...</span>
                        <span style="color: #2ecc71;">✓</span>
                    </div>
                    <div style="display: flex; justify-content: space-between; margin-bottom: 10px;">
                        <span>Génération des suggestions...</span>
                        <span style="color: #2ecc71;">✓</span>
                    </div>
                    <div style="display: flex; justify-content: space-between;">
                        <span>Enregistrement collaboratif...</span>
                        <span style="color: #2ecc71;">✓</span>
                    </div>
                </div>
                <div style="padding: 15px; background: rgba(255,255,255,0.1); border-radius: 5px;">
                    <strong>Résultat :</strong> Workflow complet exécuté avec succès!<br>
                    <strong>Temps d'exécution :</strong> 0.045s<br>
                    <strong>Mémoire utilisée :</strong> 2.3MB<br>
                    <strong>Suggestion :</strong> Ajouter une vérification pour éviter la division par zéro
                </div>
                <button class="btn btn-primary" style="margin-top: 15px;" onclick="resetDemo()">
                    <i class="fas fa-redo"></i> Réinitialiser
                </button>
            `;
            
            // Animation de progression
            setTimeout(() => {
                output.innerHTML = output.innerHTML.replace('fa-spinner', 'fa-check-circle');
                output.innerHTML = output.innerHTML.replace('Exécution de la démonstration...', 'Démonstration terminée !');
            }, 2000);
        }
        
        function showCode() {
            const output = document.getElementById('demo-output');
            output.style.display = 'block';
            output.innerHTML = `
                <h4><i class="fas fa-code"></i> Code de démonstration</h4>
                <div class="code-block" style="background: rgba(0,0,0,0.7); margin: 15px 0;">
# Démonstration du workflow complet<br>
from src.execution_engine import ExecutionEngine<br>
from src.debugger import Debugger<br>
from src.collaboration import CollaborationManager<br>
<br>
# 1. Exécution<br>
engine = ExecutionEngine(timeout=5)<br>
code = "x = 10 / 0"  # Division par zéro<br>
result = engine.execute_code(code)<br>
<br>
# 2. Debugging<br>
debugger = Debugger()<br>
analysis = debugger.analyze(result)<br>
<br>
# 3. Collaboration<br>
collab = CollaborationManager()<br>
collab.log_correction(<br>
&nbsp;&nbsp;&nbsp;&nbsp;"Utilisateur",<br>
&nbsp;&nbsp;&nbsp;&nbsp;analysis['error_type'],<br>
&nbsp;&nbsp;&nbsp;&nbsp;analysis['suggestion']<br>
)<br>
<br>
print("✓ Workflow complet exécuté!")
                </div>
                <button class="btn btn-primary" style="margin-top: 15px;" onclick="runDemo()">
                    <i class="fas fa-play"></i> Exécuter ce code
                </button>
            `;
        }
        
        function showReport() {
            const output = document.getElementById('demo-output');
            output.style.display = 'block';
            output.innerHTML = `
                <h4><i class="fas fa-chart-bar"></i> Rapport de Session</h4>
                <div style="margin: 15px 0; padding: 20px; background: rgba(255,255,255,0.1); border-radius: 10px;">
                    <div style="display: grid; grid-template-columns: repeat(2, 1fr); gap: 15px; margin-bottom: 20px;">
                        <div>
                            <strong>Durée de session :</strong><br>
                            <span style="font-size: 1.2rem; color: #2ecc71;">45m 23s</span>
                        </div>
                        <div>
                            <strong>Collaborateurs :</strong><br>
                            <span style="font-size: 1.2rem; color: #3498db;">4</span>
                        </div>
                        <div>
                            <strong>Corrections :</strong><br>
                            <span style="font-size: 1.2rem; color: #e74c3c;">12</span>
                        </div>
                        <div>
                            <strong>Taux de succès :</strong><br>
                            <span style="font-size: 1.2rem; color: #27ae60;">85%</span>
                        </div>
                    </div>
                    
                    <div>
                        <strong>Répartition des erreurs :</strong>
                        <div style="margin: 10px 0;">
                            <div style="display: flex; justify-content: space-between; margin: 5px 0;">
                                <span>ZeroDivisionError</span>
                                <span>4 (33%)</span>
                            </div>
                            <div style="height: 10px; background: #e0e0e0; border-radius: 5px; overflow: hidden;">
                                <div style="width: 33%; height: 100%; background: #e74c3c;"></div>
                            </div>
                        </div>
                        <div style="margin: 10px 0;">
                            <div style="display: flex; justify-content: space-between; margin: 5px 0;">
                                <span>NameError</span>
                                <span>3 (25%)</span>
                            </div>
                            <div style="height: 10px; background: #e0e0e0; border-radius: 5px; overflow: hidden;">
                                <div style="width: 25%; height: 100%; background: #3498db;"></div>
                            </div>
                        </div>
                        <div style="margin: 10px 0;">
                            <div style="display: flex; justify-content: space-between; margin: 5px 0;">
                                <span>SyntaxError</span>
                                <span>3 (25%)</span>
                            </div>
                            <div style="height: 10px; background: #e0e0e0; border-radius: 5px; overflow: hidden;">
                                <div style="width: 25%; height: 100%; background: #f39c12;"></div>
                            </div>
                        </div>
                    </div>
                </div>
            `;
        }
        
        function resetDemo() {
            document.getElementById('demo-output').style.display = 'none';
        }
        
        // Animation au défilement
        document.addEventListener('DOMContentLoaded', function() {
            const sections = document.querySelectorAll('.section');
            
            const observer = new IntersectionObserver((entries) => {
                entries.forEach(entry => {
                    if (entry.isIntersecting) {
                        entry.target.style.opacity = '1';
                        entry.target.style.transform = 'translateY(0)';
                    }
                });
            }, { threshold: 0.1 });
            
            sections.forEach(section => {
                section.style.opacity = '0';
                section.style.transform = 'translateY(20px)';
                section.style.transition = 'opacity 0.5s ease, transform 0.5s ease';
                observer.observe(section);
            });
            
            // Navigation fluide
            document.querySelectorAll('a[href^="#"]').forEach(anchor => {
                anchor.addEventListener('click', function(e) {
                    e.preventDefault();
                    const targetId = this.getAttribute('href');
                    if (targetId === '#') return;
                    
                    const targetElement = document.querySelector(targetId);
                    if (targetElement) {
                        window.scrollTo({
                            top: targetElement.offsetTop - 80,
                            behavior: 'smooth'
                        });
                    }
                });
            });
        });
    </script>
</body>
</html>