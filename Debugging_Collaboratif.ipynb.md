{
 "cells": [
  {
   "cell_type": "markdown",
   "metadata": {},
   "source": [
    "# Démonstration du Projet Python - Debugging Collaboratif\n",
    "\n",
    "Ce notebook illustre l'utilisation des trois modules principaux du projet :\n",
    "1. **Moteur d'exécution** - Exécution sécurisée de code Python\n",
    "2. **Debugger** - Analyse des erreurs et suggestions\n",
    "3. **Collaboration** - Gestion des sessions collaboratives\n",
    "\n",
    "## Installation préalable\n",
    "\n",
    "```bash\n",
    "pip install psutil loguru\n",
    "```"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": null,
   "metadata": {},
   "outputs": [],
   "source": [
    "# Importer les modules du projet\n",
    "import sys\n",
    "import os\n",
    "sys.path.append('src')\n",
    "\n",
    "from execution_engine import ExecutionEngine\n",
    "from debugger import Debugger\n",
    "from collaboration import CollaborationManager"
   ]
  },
  {
   "cell_type": "markdown",
   "metadata": {},
   "source": [
    "# 1. Module d'Exécution (Execution Engine)"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": null,
   "metadata": {},
   "outputs": [],
   "source": [
    "# Initialiser le moteur d'exécution\n",
    "print(\"=== MOTEUR D'EXÉCUTION ===\")\n",
    "engine = ExecutionEngine(timeout=5, max_memory_mb=50)"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": null,
   "metadata": {},
   "outputs": [],
   "source": [
    "# Test 1: Code correct\n",
    "print(\"\\n--- Test 1: Code correct ---\")\n",
    "code_correct = \"\"\"\n",
    "print(\"Bienvenue dans le moteur d'exécution!\")\n",
    "for i in range(3):\n",
    "    print(f\"Étape {i + 1}\")\n",
    "    \n",
    "# Calcul simple\n",
    "resultat = 10 * 5\n",
    "print(f\"Résultat du calcul: {resultat}\")\n",
    "\"\"\"\n",
    "\n",
    "result = engine.execute_code(code_correct)\n",
    "print(f\"Succès: {result['success']}\")\n",
    "print(f\"Output:\\n{result['output']}\")\n",
    "print(f\"Temps d'exécution: {result['execution_time']:.4f}s\")\n",
    "print(f\"Mémoire utilisée: {result['memory_used']:.2f}MB\")"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": null,
   "metadata": {},
   "outputs": [],
   "source": [
    "# Test 2: Code avec erreur\n",
    "print(\"\\n--- Test 2: Code avec erreur ---\")\n",
    "code_erreur = \"\"\"\n",
    "# Ce code contient une erreur délibérée\n",
    "print(\"Début du programme\")\n",
    "\n",
    "# Erreur: variable non définie\n",
    "print(variable_inexistante)\n",
    "\n",
    "print(\"Cette ligne ne sera jamais atteinte\")\n",
    "\"\"\"\n",
    "\n",
    "result = engine.execute_code(code_erreur)\n",
    "print(f\"Succès: {result['success']}\")\n",
    "print(f\"Erreur: {result['error']}\")\n",
    "if result['traceback']:\n",
    "    print(f\"Traceback: {result['traceback'][:200]}...\")"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": null,
   "metadata": {},
   "outputs": [],
   "source": [
    "# Validation de code\n",
    "print(\"\\n--- Validation de code ---\")\n",
    "code_valide = \"print('Hello World')\"\n",
    "code_invalide = \"print('test'  # Parenthèse manquante\"\n",
    "\n",
    "valide, msg_valide = engine.validate_code(code_valide)\n",
    "invalide, msg_invalide = engine.validate_code(code_invalide)\n",
    "\n",
    "print(f\"Code 1 valide: {valide} -> {msg_valide}\")\n",
    "print(f\"Code 2 valide: {invalide} -> {msg_invalide}\")"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": null,
   "metadata": {},
   "outputs": [],
   "source": [
    "# Statistiques\n",
    "print(\"\\n--- Statistiques ---\")\n",
    "stats = engine.get_stats()\n",
    "for key, value in stats.items():\n",
    "    print(f\"{key}: {value}\")"
   ]
  },
  {
   "cell_type": "markdown",
   "metadata": {},
   "source": [
    "# 2. Module de Debugging"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": null,
   "metadata": {},
   "outputs": [],
   "source": [
    "# Initialiser le debugger\n",
    "print(\"\\n\\n=== MODULE DE DEBUGGING ===\")\n",
    "debugger = Debugger()"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": null,
   "metadata": {},
   "outputs": [],
   "source": [
    "# Analyser l'erreur du test précédent\n",
    "print(\"\\n--- Analyse de l'erreur ---\")\n",
    "analysis = debugger.analyze(result)\n",
    "print(\"Analyse complète de l'erreur:\")\n",
    "for key, value in analysis.items():\n",
    "    print(f\"  {key}: {value}\")"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": null,
   "metadata": {},
   "outputs": [],
   "source": [
    "# Obtenir un rapport formaté\n",
    "print(\"\\n--- Rapport formaté ---\")\n",
    "report = debugger.format_report(analysis)\n",
    "print(report)"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": null,
   "metadata": {},
   "outputs": [],
   "source": [
    "# Test avec différents types d'erreurs\n",
    "print(\"\\n--- Test avec différentes erreurs ---\")\n",
    "\n",
    "# Simulation d'erreurs\n",
    "erreurs_test = [\n",
    "    {\n",
    "        'success': False,\n",
    "        'error': 'NameError: name \"x\" is not defined',\n",
    "        'output': '',\n",
    "        'traceback': 'Traceback (most recent call last):\\n  File \"<string>\", line 1, in <module>\\nNameError: name \"x\" is not defined'\n",
    "    },\n",
    "    {\n",
    "        'success': False,\n",
    "        'error': 'ZeroDivisionError: division by zero',\n",
    "        'output': '',\n",
    "        'traceback': 'Traceback (most recent call last):\\n  File \"<string>\", line 3, in <module>\\nZeroDivisionError: division by zero'\n",
    "    },\n",
    "    {\n",
    "        'success': False,\n",
    "        'error': 'SyntaxError: invalid syntax',\n",
    "        'output': '',\n",
    "        'traceback': 'Traceback (most recent call last):\\n  File \"<string>\", line 1\\n    print(\\\"test\\\"\\n               ^\\nSyntaxError: unexpected EOF while parsing'\n",
    "    }\n",
    "]\n",
    "\n",
    "for i, erreur in enumerate(erreurs_test, 1):\n",
    "    print(f\"\\nErreur {i}:\")\n",
    "    analyse = debugger.analyze(erreur)\n",
    "    print(f\"  Type: {analyse.get('error_type', 'Inconnu')}\")\n",
    "    print(f\"  Suggestion: {analyse.get('suggestion', 'Pas de suggestion')[0:80]}...\")"
   ]
  },
  {
   "cell_type": "markdown",
   "metadata": {},
   "source": [
    "# 3. Module de Collaboration"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": null,
   "metadata": {},
   "outputs": [],
   "source": [
    "# Initialiser le gestionnaire de collaboration\n",
    "print(\"\\n\\n=== MODULE DE COLLABORATION ===\")\n",
    "collab = CollaborationManager()"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": null,
   "metadata": {},
   "outputs": [],
   "source": [
    "# Enregistrer des collaborateurs\n",
    "print(\"\\n--- Enregistrement des membres ---\")\n",
    "membres = [\"Sofiane\", \"Ilyes\", \"Faiçal\", \"Abderrahmane\"]\n",
    "for membre in membres:\n",
    "    collab.register_collaborator(membre)\n",
    "    print(f\"✓ {membre} ajouté à la session\")"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": null,
   "metadata": {},
   "outputs": [],
   "source": [
    "# Enregistrer des corrections\n",
    "print(\"\\n--- Journal des corrections ---\")\n",
    "corrections = [\n",
    "    (\"Sofiane\", \"TimeoutError\", \"Optimisation de la boucle pour réduire le temps d'exécution\"),\n",
    "    (\"Ilyes\", \"NameError\", \"Ajout de la définition de la variable manquante\"),\n",
    "    (\"Faiçal\", \"SyntaxError\", \"Correction des parenthèses manquantes\"),\n",
    "    (\"Abderrahmane\", \"Documentation\", \"Mise à jour de la documentation du module\"),\n",
    "    (\"Ilyes\", \"ZeroDivisionError\", \"Ajout de vérification pour éviter la division par zéro\")\n",
    "]\n",
    "\n",
    "for collaborateur, erreur, correction in corrections:\n",
    "    collab.log_correction(collaborateur, erreur, correction)\n",
    "    print(f\"✓ Correction enregistrée: {collaborateur} -> {erreur}\")"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": null,
   "metadata": {},
   "outputs": [],
   "source": [
    "# Afficher le rapport de collaboration\n",
    "print(\"\\n--- Rapport de collaboration ---\")\n",
    "rapport = collab.format_collab_report()\n",
    "print(rapport)"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": null,
   "metadata": {},
   "outputs": [],
   "source": [
    "# Obtenir le résumé de session\n",
    "print(\"\\n--- Résumé de session ---\")\n",
    "summary = collab.get_session_summary()\n",
    "for key, value in summary.items():\n",
    "    if key != 'fixes':  # On affiche pas la liste complète des fixes ici\n",
    "        print(f\"{key}: {value}\")"
   ]
  },
  {
   "cell_type": "markdown",
   "metadata": {},
   "source": [
    "# 4. Intégration complète des 3 modules"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": null,
   "metadata": {},
   "outputs": [],
   "source": [
    "# Démonstration d'un workflow complet\n",
    "print(\"\\n\\n=== WORKFLOW COMPLET ===\")\n",
    "print(\"1. Exécution -> 2. Debugging -> 3. Collaboration\\n\")\n",
    "\n",
    "# Étape 1: Exécution\n",
    "print(\"ÉTAPE 1: Exécution du code\")\n",
    "code_probleme = \"\"\"\n",
    "def calculer_moyenne(nombres):\n",
    "    total = sum(nombres)\n",
    "    return total / len(nombres)\n",
    "\n",
    "# Liste vide - va causer une ZeroDivisionError\n",
    "notes = []\n",
    "moyenne = calculer_moyenne(notes)\n",
    "print(f\"Moyenne: {moyenne}\")\n",
    "\"\"\"\n",
    "\n",
    "resultat_execution = engine.execute_code(code_probleme)\n",
    "print(f\"Exécution réussie: {resultat_execution['success']}\")\n",
    "print(f\"Erreur détectée: {resultat_execution['error']}\")\n",
    "\n",
    "# Étape 2: Debugging\n",
    "print(\"\\nÉTAPE 2: Analyse du débogage\")\n",
    "analyse_erreur = debugger.analyze(resultat_execution)\n",
    "print(f\"Type d'erreur: {analyse_erreur['error_type']}\")\n",
    "print(f\"Ligne problématique: {analyse_erreur['line_number']}\")\n",
    "print(f\"Suggestion: {analyse_erreur['suggestion']}\")\n",
    "\n",
    "# Étape 3: Collaboration\n",
    "print(\"\\nÉTAPE 3: Enregistrement collaboratif\")\n",
    "collab.log_correction(\n",
    "    collaborator=\"Ilyes\",\n",
    "    error_type=analyse_erreur['error_type'],\n",
    "    fix_description=f\"Correction proposée: {analyse_erreur['suggestion']}\"\n",
    ")\n",
    "\n",
    "print(\"\\n✓ Workflow complet exécuté avec succès!\")"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": null,
   "metadata": {},
   "outputs": [],
   "source": [
    "# Afficher le rapport final\n",
    "print(\"\\n\" + \"=\"*60)\n",
    "print(\"RAPPORT FINAL DE LA DÉMONSTRATION\")\n",
    "print(\"=\"*60)\n",
    "\n",
    "# Statistiques d'exécution\n",
    "print(\"\\n📊 STATISTIQUES D'EXÉCUTION:\")\n",
    "stats_final = engine.get_stats()\n",
    "print(f\"  • Total exécutions: {stats_final['total_executions']}\")\n",
    "print(f\"  • Taux de succès: {stats_final['success_rate']:.1f}%\")\n",
    "print(f\"  • Temps moyen: {stats_final['avg_execution_time']:.3f}s\")\n",
    "print(f\"  • Mémoire moyenne: {stats_final['avg_memory_used']:.2f}MB\")\n",
    "\n",
    "# Résumé de collaboration\n",
    "print(\"\\n👥 ACTIVITÉ COLLABORATIVE:\")\n",
    "summary_final = collab.get_session_summary()\n",
    "print(f\"  • Nombre de collaborateurs: {summary_final['total_collaborators']}\")\n",
    "print(f\"  • Nombre de corrections: {summary_final['total_fixes']}\")\n",
    "print(f\"  • Durée de session: {summary_final['duration']}\")\n",
    "\n",
    "# Types d'erreurs rencontrées\n",
    "print(\"\\n⚠️  TYPES D'ERREURS RENCONTRÉES:\")\n",
    "erreurs_types = {}\n",
    "for fix in summary_final['fixes']:\n",
    "    err_type = fix['error_type']\n",
    "    erreurs_types[err_type] = erreurs_types.get(err_type, 0) + 1\n",
    "\n",
    "for err_type, count in erreurs_types.items():\n",
    "    print(f\"  • {err_type}: {count} occurrence(s)\")\n",
    "\n",
    "print(\"\\n\" + \"=\"*60)\n",
    "print(\"DÉMONSTRATION TERMINÉE\")\n",
    "print(\"=\"*60)"
   ]
  },
  {
   "cell_type": "markdown",
   "metadata": {},
   "source": [
    "# 5. Code de test pour l'utilisateur\n",
    "\n",
    "Essayez d'exécuter du code avec différentes erreurs pour voir comment le système réagit :"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": null,
   "metadata": {},
   "outputs": [],
   "source": [
    "# Cellule de test interactive\n",
    "code_test = \"\"\"\n",
    "# Essayez de modifier ce code pour tester différentes erreurs\n",
    "\n",
    "# Exemple 1: Erreur de syntaxe\n",
    "# print(\"Hello\"  # Décommentez pour tester\n",
    "\n",
    "# Exemple 2: Variable non définie\n",
    "# print(x)  # Décommentez pour tester\n",
    "\n",
    "# Exemple 3: Division par zéro\n",
    "# result = 10 / 0  # Décommentez pour tester\n",
    "\n",
    "# Exemple 4: Code correct\n",
    "print(\"Code de test exécuté avec succès!\")\n",
    "liste = [1, 2, 3, 4, 5]\n",
    "somme = sum(liste)\n",
    "print(f\"Somme des éléments: {somme}\")\n",
    "\"\"\"\n",
    "\n",
    "# Exécutez le code de test\n",
    "resultat_test = engine.execute_code(code_test)\n",
    "\n",
    "if resultat_test['success']:\n",
    "    print(\"✅ Exécution réussie!\")\n",
    "    print(f\"Output:\\n{resultat_test['output']}\")\n",
    "else:\n",
    "    print(\"❌ Erreur détectée!\")\n",
    "    print(f\"Type: {resultat_test['error']}\")\n",
    "    \n",
    "    # Analyser avec le debugger\n",
    "    analyse_test = debugger.analyze(resultat_test)\n",
    "    print(f\"\\n📋 Analyse du debugger:\")\n",
    "    print(f\"   Suggestion: {analyse_test['suggestion']}\")\n",
    "    \n",
    "    # Enregistrer dans la collaboration\n",
    "    collab.log_correction(\n",
    "        collaborator=\"Utilisateur\", \n",
    "        error_type=analyse_test['error_type'],\n",
    "        fix_description=\"Erreur détectée pendant le test interactif\"\n",
    "    )"
   ]
  },
  {
   "cell_type": "markdown",
   "metadata": {},
   "source": [
    "## Conclusion\n",
    "\n",
    "Cette démonstration montre comment les trois modules fonctionnent ensemble :\n",
    "\n",
    "1. **Le moteur d'exécution** exécute le code en toute sécurité\n",
    "2. **Le debugger** analyse les erreurs et fournit des suggestions\n",
    "3. **Le module de collaboration** garde une trace des corrections apportées\n",
    "\n",
    "Cette architecture permet un débogage collaboratif efficace où plusieurs développeurs peuvent travailler ensemble pour résoudre des problèmes de code."
   ]
  },
  {
   "cell_type": "code",
   "execution_count": null,
   "metadata": {},
   "outputs": [],
   "source": [
    "# Export du rapport final\n",
    "print(\"\\n💾 Export des données...\")\n",
    "\n",
    "# Historique des exécutions\n",
    "print(f\"\\nHistorique des exécutions (5 dernières):\")\n",
    "historique = engine.get_history(limit=5)\n",
    "for i, entry in enumerate(historique, 1):\n",
    "    code_preview = entry['code'][:50] + \"...\" if len(entry['code']) > 50 else entry['code']\n",
    "    succes = \"✅\" if entry['result']['success'] else \"❌\"\n",
    "    print(f\"{i}. {succes} {code_preview}\")\n",
    "\n",
    "# Dernières corrections\n",
    "print(f\"\\nDernières corrections enregistrées:\")\n",
    "fixes_recentes = collab.get_session_summary()['fixes'][-3:]\n",
    "for fix in fixes_recentes:\n",
    "    print(f\"• {fix['collaborator']} a corrigé: {fix['error_type']}\")\n",
    "\n",
    "print(\"\\n✨ La démonstration est terminée!\")"
   ]
  }
 ],
 "metadata": {
  "kernelspec": {
   "display_name": "Python 3",
   "language": "python",
   "name": "python3"
  },
  "language_info": {
   "codemirror_mode": {
    "name": "ipython",
    "version": 3
   },
   "file_extension": ".py",
   "mimetype": "text/x-python",
   "name": "python",
   "nbconvert_exporter": "python",
   "pygments_lexer": "ipython3",
   "version": "3.8.0"
  }
 },
 "nbformat": 4,
 "nbformat_minor": 4
}