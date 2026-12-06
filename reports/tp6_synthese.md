# Orchestrateur ou integration continue ? (TP06)

| Critere | Prefect (orchestrateur) | GitHub Actions (CI) |
|---|---|---|
| Ce qui declenche l'execution | Planification (cron), declenchement manuel (Quick run) ou API | Evenement Git (`git push`, pull request) ou `workflow_dispatch` |
| Ou s'execute le traitement | Sur le poste ou un worker connecte au serveur Prefect | Sur un runner Linux heberge par GitHub |
| Qui surveille, et ou | L'equipe MLOps dans l'interface web Prefect (Runs, Deployments) | Les developpeurs dans l'onglet Actions de GitHub |
| Ce qui se passe en cas d'echec | Reessais automatiques configures (`retries`), puis statut Failed | Job en echec (croix rouge), commit marque rouge |
| Type de tache adapte | Reentrainement periodique, batch ML, pipelines de donnees | Tests, validation qualite, verification reproductibilite du code |
| Ce qui est versionne dans Git | `flow_mlops.py`, `planifier.py`, `prefect.yaml` | `.github/workflows/ci.yml`, `verifier_qualite.py`, `requirements-ci.txt` |

## Conclusion (5 lignes)
La chaine d'integration continue (GitHub Actions) valide automatiquement chaque modification du code avant qu'elle n'atteigne la production en rejouant le pipeline et le seuil F1.
L'orchestrateur (Prefect) execute, planifie et supervise les traitements recurrents de reentrainement a l'aide de taches observables, de work pools et de workers.
En cas d'echec sur la regle de qualite, Prefect bloque la notification tandis que GitHub Actions bloque la validation du commit.
Les deux outils repondent a des besoins differents : la CI verifie le code a chaque push, l'orchestrateur gere l'exploitation periodique.
Ils sont donc complementaires et aucun ne remplace l'autre dans un cycle MLOps complet.
