# Mission 2 : tests de l'agent G18 « Buzz ou tendance durable »

Notebook de tests du pipeline IA G18 (hackathon HETIC × Givaudan), tâches 2 à 7 :
compréhension et pertinence, besoins ambigus, hallucinations, résistance aux manipulations,
proactivité, puis rejeu après amélioration.

Le notebook [`agent_llm_mission2.ipynb`](agent_llm_mission2.ipynb) est enregistré **avec ses sorties** :
on peut le lire directement sur GitHub sans rien installer.

## Exécuter le notebook

Il faut :

- le dépôt `hackathon-app` (code du pipeline, dans `ia/pipeline/`), qui n'est pas inclus ici ;
- [Ollama](https://ollama.com) en local avec le modèle `qwen3:8b` ;
- Python 3 avec `pandas` et `jupyter`.

Indiquez où se trouve `hackathon-app` avec la variable `HACKATHON_APP_REPO`.
Sans elle, le notebook cherche un dossier `hackathon-app` à côté de ce dépôt.

```powershell
$env:HACKATHON_APP_REPO = "C:\chemin\vers\hackathon-app"
jupyter notebook agent_llm_mission2.ipynb
```

Le notebook ne fait que lire `hackathon-app` : il n'y écrit aucun fichier et le vérifie à la fin.
Les articles et le « secret » utilisés dans les tests sont fictifs.
