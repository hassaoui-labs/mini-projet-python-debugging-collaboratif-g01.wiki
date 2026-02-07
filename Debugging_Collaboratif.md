# %% [markdown]
# # Démonstration du Projet Python - Debugging Collaboratif
# 
# Ce notebook illustre l'utilisation des trois modules principaux du projet :
# 1. **Moteur d'exécution** - Exécution sécurisée de code Python
# 2. **Debugger** - Analyse des erreurs et suggestions
# 3. **Collaboration** - Gestion des sessions collaboratives
# 
# ## Installation préalable
# 
# ```bash
# pip install psutil loguru
# ```

# %%
# Importer les modules du projet
import sys
import os
sys.path.append('src')

from execution_engine import ExecutionEngine
from debugger import Debugger
from collaboration import CollaborationManager

# %% [markdown]
# # 1. Module d'Exécution (Execution Engine)

# %%
# Initialiser le moteur d'exécution
print("=== MOTEUR D'EXÉCUTION ===")
engine = ExecutionEngine(timeout=5, max_memory_mb=50)

# %%
# Test 1: Code correct
print("\n--- Test 1: Code correct ---")
code_correct = """
print("Bienvenue dans le moteur d'exécution!")
for i in range(3):
    print(f"Étape {i + 1}")
    
# Calcul simple
resultat = 10 * 5
print(f"Résultat du calcul: {resultat}")
"""

result = engine.execute_code(code_correct)
print(f"Succès: {result['success']}")
print(f"Output:\n{result['output']}")
print(f"Temps d'exécution: {result['execution_time']:.4f}s")
print(f"Mémoire utilisée: {result['memory_used']:.2f}MB")

# %%
# Test 2: Code avec erreur
print("\n--- Test 2: Code avec erreur ---")
code_erreur = """
# Ce code contient une erreur délibérée
print("Début du programme")

# Erreur: variable non définie
print(variable_inexistante)

print("Cette ligne ne sera jamais atteinte")
"""

result = engine.execute_code(code_erreur)
print(f"Succès: {result['success']}")
print(f"Erreur: {result['error']}")
if result['traceback']:
    print(f"Traceback: {result['traceback'][:200]}...")

# %%
# Validation de code
print("\n--- Validation de code ---")
code_valide = "print('Hello World')"
code_invalide = "print('test'  # Parenthèse manquante"

valide, msg_valide = engine.validate_code(code_valide)
invalide, msg_invalide = engine.validate_code(code_invalide)

print(f"Code 1 valide: {valide} -> {msg_valide}")
print(f"Code 2 valide: {invalide} -> {msg_invalide}")

# %%
# Statistiques
print("\n--- Statistiques ---")
stats = engine.get_stats()
for key, value in stats.items():
    print(f"{key}: {value}")

# %% [markdown]
# # 2. Module de Debugging

# %%
# Initialiser le debugger
print("\n\n=== MODULE DE DEBUGGING ===")
debugger = Debugger()

# %%
# Analyser l'erreur du test précédent
print("\n--- Analyse de l'erreur ---")
analysis = debugger.analyze(result)
print("Analyse complète de l'erreur:")
for key, value in analysis.items():
    print(f"  {key}: {value}")

# %%
# Obtenir un rapport formaté
print("\n--- Rapport formaté ---")
report = debugger.format_report(analysis)
print(report)

# %%
# Test avec différents types d'erreurs
print("\n--- Test avec différentes erreurs ---")

# Simulation d'erreurs
erreurs_test = [
    {
        'success': False,
        'error': 'NameError: name "x" is not defined',
        'output': '',
        'traceback': 'Traceback (most recent call last):\n  File "<string>", line 1, in <module>\nNameError: name "x" is not defined'
    },
    {
        'success': False,
        'error': 'ZeroDivisionError: division by zero',
        'output': '',
        'traceback': 'Traceback (most recent call last):\n  File "<string>", line 3, in <module>\nZeroDivisionError: division by zero'
    },
    {
        'success': False,
        'error': 'SyntaxError: invalid syntax',
        'output': '',
        'traceback': 'Traceback (most recent call last):\n  File "<string>", line 1\n    print("test"\n               ^\nSyntaxError: unexpected EOF while parsing'
    }
]

for i, erreur in enumerate(erreurs_test, 1):
    print(f"\nErreur {i}:")
    analyse = debugger.analyze(erreur)
    print(f"  Type: {analyse.get('error_type', 'Inconnu')}")
    print(f"  Suggestion: {analyse.get('suggestion', 'Pas de suggestion')[0:80]}...")

# %% [markdown]
# # 3. Module de Collaboration

# %%
# Initialiser le gestionnaire de collaboration
print("\n\n=== MODULE DE COLLABORATION ===")
collab = CollaborationManager()

# %%
# Enregistrer des collaborateurs
print("\n--- Enregistrement des membres ---")
membres = ["Sofiane", "Ilyes", "Faiçal", "Abderrahmane"]
for membre in membres:
    collab.register_collaborator(membre)
    print(f"✓ {membre} ajouté à la session")

# %%
# Enregistrer des corrections
print("\n--- Journal des corrections ---")
corrections = [
    ("Sofiane", "TimeoutError", "Optimisation de la boucle pour réduire le temps d'exécution"),
    ("Ilyes", "NameError", "Ajout de la définition de la variable manquante"),
    ("Faiçal", "SyntaxError", "Correction des parenthèses manquantes"),
    ("Abderrahmane", "Documentation", "Mise à jour de la documentation du module"),
    ("Ilyes", "ZeroDivisionError", "Ajout de vérification pour éviter la division par zéro")
]

for collaborateur, erreur, correction in corrections:
    collab.log_correction(collaborateur, erreur, correction)
    print(f"✓ Correction enregistrée: {collaborateur} -> {erreur}")

# %%
# Afficher le rapport de collaboration
print("\n--- Rapport de collaboration ---")
rapport = collab.format_collab_report()
print(rapport)

# %%
# Obtenir le résumé de session
print("\n--- Résumé de session ---")
summary = collab.get_session_summary()
for key, value in summary.items():
    if key != 'fixes':  # On affiche pas la liste complète des fixes ici
        print(f"{key}: {value}")

# %% [markdown]
# # 4. Intégration complète des 3 modules

# %%
# Démonstration d'un workflow complet
print("\n\n=== WORKFLOW COMPLET ===")
print("1. Exécution -> 2. Debugging -> 3. Collaboration\n")

# Étape 1: Exécution
print("ÉTAPE 1: Exécution du code")
code_probleme = """
def calculer_moyenne(nombres):
    total = sum(nombres)
    return total / len(nombres)

# Liste vide - va causer une ZeroDivisionError
notes = []
moyenne = calculer_moyenne(notes)
print(f"Moyenne: {moyenne}")
"""

resultat_execution = engine.execute_code(code_probleme)
print(f"Exécution réussie: {resultat_execution['success']}")
print(f"Erreur détectée: {resultat_execution['error']}")

# Étape 2: Debugging
print("\nÉTAPE 2: Analyse du débogage")
analyse_erreur = debugger.analyze(resultat_execution)
print(f"Type d'erreur: {analyse_erreur['error_type']}")
print(f"Ligne problématique: {analyse_erreur['line_number']}")
print(f"Suggestion: {analyse_erreur['suggestion']}")

# Étape 3: Collaboration
print("\nÉTAPE 3: Enregistrement collaboratif")
collab.log_correction(
    collaborator="Ilyes",
    error_type=analyse_erreur['error_type'],
    fix_description=f"Correction proposée: {analyse_erreur['suggestion']}"
)

print("\n✓ Workflow complet exécuté avec succès!")

# %%
# Afficher le rapport final
print("\n" + "="*60)
print("RAPPORT FINAL DE LA DÉMONSTRATION")
print("="*60)

# Statistiques d'exécution
print("\n📊 STATISTIQUES D'EXÉCUTION:")
stats_final = engine.get_stats()
print(f"  • Total exécutions: {stats_final['total_executions']}")
print(f"  • Taux de succès: {stats_final['success_rate']:.1f}%")
print(f"  • Temps moyen: {stats_final['avg_execution_time']:.3f}s")
print(f"  • Mémoire moyenne: {stats_final['avg_memory_used']:.2f}MB")

# Résumé de collaboration
print("\n👥 ACTIVITÉ COLLABORATIVE:")
summary_final = collab.get_session_summary()
print(f"  • Nombre de collaborateurs: {summary_final['total_collaborators']}")
print(f"  • Nombre de corrections: {summary_final['total_fixes']}")
print(f"  • Durée de session: {summary_final['duration']}")

# Types d'erreurs rencontrées
print("\n⚠️  TYPES D'ERREURS RENCONTRÉES:")
erreurs_types = {}
for fix in summary_final['fixes']:
    err_type = fix['error_type']
    erreurs_types[err_type] = erreurs_types.get(err_type, 0) + 1

for err_type, count in erreurs_types.items():
    print(f"  • {err_type}: {count} occurrence(s)")

print("\n" + "="*60)
print("DÉMONSTRATION TERMINÉE")
print("="*60)

# %% [markdown]
# # 5. Code de test pour l'utilisateur
# 
# Essayez d'exécuter du code avec différentes erreurs pour voir comment le système réagit :

# %%
# Cellule de test interactive
code_test = """
# Essayez de modifier ce code pour tester différentes erreurs

# Exemple 1: Erreur de syntaxe
# print("Hello"  # Décommentez pour tester

# Exemple 2: Variable non définie
# print(x)  # Décommentez pour tester

# Exemple 3: Division par zéro
# result = 10 / 0  # Décommentez pour tester

# Exemple 4: Code correct
print("Code de test exécuté avec succès!")
liste = [1, 2, 3, 4, 5]
somme = sum(liste)
print(f"Somme des éléments: {somme}")
"""

# Exécutez le code de test
resultat_test = engine.execute_code(code_test)

if resultat_test['success']:
    print("✅ Exécution réussie!")
    print(f"Output:\n{resultat_test['output']}")
else:
    print("❌ Erreur détectée!")
    print(f"Type: {resultat_test['error']}")
    
    # Analyser avec le debugger
    analyse_test = debugger.analyze(resultat_test)
    print(f"\n📋 Analyse du debugger:")
    print(f"   Suggestion: {analyse_test['suggestion']}")
    
    # Enregistrer dans la collaboration
    collab.log_correction(
        collaborator="Utilisateur", 
        error_type=analyse_test['error_type'],
        fix_description="Erreur détectée pendant le test interactif"
    )

# %% [markdown]
# ## Conclusion
# 
# Cette démonstration montre comment les trois modules fonctionnent ensemble :
# 
# 1. **Le moteur d'exécution** exécute le code en toute sécurité
# 2. **Le debugger** analyse les erreurs et fournit des suggestions
# 3. **Le module de collaboration** garde une trace des corrections apportées
# 
# Cette architecture permet un débogage collaboratif efficace où plusieurs développeurs peuvent travailler ensemble pour résoudre des problèmes de code.

# %%
# Export du rapport final
print("\n💾 Export des données...")

# Historique des exécutions
print(f"\nHistorique des exécutions (5 dernières):")
historique = engine.get_history(limit=5)
for i, entry in enumerate(historique, 1):
    code_preview = entry['code'][:50] + "..." if len(entry['code']) > 50 else entry['code']
    succes = "✅" if entry['result']['success'] else "❌"
    print(f"{i}. {succes} {code_preview}")

# Dernières corrections
print(f"\nDernières corrections enregistrées:")
fixes_recentes = collab.get_session_summary()['fixes'][-3:]
for fix in fixes_recentes:
    print(f"• {fix['collaborator']} a corrigé: {fix['error_type']}")

print("\n✨ La démonstration est terminée!")