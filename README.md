# Lab 2 : Code Source Management

## **Étape 1 : Initialiser Git dans mlops-lab-01**

Le projet *mlops-lab-01* a été placé sous contrôle de version en initialisant un dépôt Git à la racine du dossier. Un fichier *.gitignore* a ensuite été créé afin de définir les fichiers et répertoires à exclure du suivi, tels que l’environnement virtuel, les données, les modèles et les logs. L’état du dépôt a été vérifié avec la commande *git status*, confirmant que le dépôt est correctement initialisé et prêt pour le premier commit.

<img width="1686" height="788" alt="image" src="https://github.com/user-attachments/assets/bb8e7d79-b4ae-42c7-b919-71d7ce04e346" />

## **Étape 2 : Premier commit du projet MLOps**

Le premier commit du projet MLOps a été réalisé après l’initialisation du dépôt Git. Les fichiers essentiels du projet ont été ajoutés, notamment le code source et les fichiers de configuration du registry, tandis que les données ont été exclues via le fichier `.gitignore`. Ce commit marque la première version stable de la structure du projet et constitue le point de départ du suivi des évolutions du pipeline MLOps.

<img width="1729" height="747" alt="image" src="https://github.com/user-attachments/assets/55c591f2-1699-4647-b484-302ab2161b3c" />

## **Étape 3 : Observer une modification avec git diff**

Dans cette étape, nous avons modifié un script existant (`src/monitor_drift.py`) en ajustant le paramètre `z_threshold` utilisé pour la détection de dérive des données (de **2.5 à 2.0**).
La commande `git diff` a permis de visualiser précisément les différences entre la version modifiée et le dernier commit.
Après validation, le fichier modifié a été ajouté à l’index avec `git add`, puis les différences en staging ont été vérifiées à l’aide de `git diff --staged`.
Enfin, la modification a été enregistrée dans l’historique Git via un commit clair et explicite : refactor(monitoring): adjust default drift threshold
Cette étape illustre l’intérêt de Git pour **suivre, comprendre et tracer finement chaque modification du code** dans un projet MLOps.

<img width="1731" height="478" alt="image" src="https://github.com/user-attachments/assets/f0316bb8-9189-4e88-95ee-898f0f5b23cd" />

<img width="1732" height="641" alt="image" src="https://github.com/user-attachments/assets/39fcef48-db4f-457c-9192-82c93957296c" />

## **Étape 4 : Créer une branche de fonctionnalité liée au lab**

Dans cette étape, une branche de fonctionnalité nommée `feature/api-request-id` a été créée afin de développer une amélioration sans impacter la branche principale. Une modification a été apportée au fichier `src/api.py` pour améliorer la gestion du `request_id`. Les changements ont ensuite été ajoutés et validés par un commit dédié. Enfin, la liste des branches a été vérifiée et un retour sur la branche principale (`master`) a été effectué, illustrant une bonne pratique de travail avec Git basée sur l’isolation des fonctionnalités.

<img width="1727" height="489" alt="image" src="https://github.com/user-attachments/assets/d3083a64-dd81-4b39-afeb-6e7b6926d341" />

## **Étape 5 : Fusionner la branche feature dans la branche principale**

Lors de cette étape, la branche de fonctionnalité `feature/api-request-id` a été fusionnée dans la branche principale `master`. La fusion s’est effectuée sans conflit par *fast-forward merge*. L’historique Git montre que le commit lié à l’amélioration de la gestion du `request_id` est désormais intégré dans la branche principale du projet.

<img width="1729" height="436" alt="image" src="https://github.com/user-attachments/assets/1348eb51-303e-4039-9329-8b702f37e599" />

## **Étape 6 : Créer un conflit de merge sur src/train.py**

Une situation de conflit de fusion a été volontairement créée sur le fichier `src/train.py` en modifiant la même variable (`gate_f1`) dans deux branches différentes. Lors de la tentative de fusion de la branche `feature/change-gate` dans la branche principale, Git a détecté un conflit. Celui-ci a été résolu manuellement en choisissant une valeur finale cohérente (`gate_f1 = 0.64`), puis la fusion a été validée par un commit. Cette étape permet d’illustrer la gestion des conflits de merge dans un workflow Git.

<img width="1701" height="703" alt="image" src="https://github.com/user-attachments/assets/a24b8a7b-f3df-4b17-a59f-f32b22399dcd" />

<img width="1723" height="90" alt="image" src="https://github.com/user-attachments/assets/cddd0a3f-cfd0-450a-ba14-a96069d04f24" />

## **Étape 7 : Utiliser git stash dans le contexte du lab**

Lors de cette étape, la commande `git stash` a été utilisée pour mettre temporairement de côté des modifications non destinées à être committées. Après modification du fichier `src/rollback.py`, l’état du dépôt a été vérifié avec `git status`, puis les changements ont été sauvegardés avec `git stash`. La liste des stash a été consultée à l’aide de `git stash list`, et les modifications ont ensuite été restaurées avec `git stash apply`. Cette étape illustre l’utilité de `git stash` pour gérer des changements temporaires sans impacter l’historique des commits.

<img width="1712" height="417" alt="image" src="https://github.com/user-attachments/assets/32000ac5-bd24-49b0-848e-41d481f20fd3" />

<img width="1719" height="560" alt="image" src="https://github.com/user-attachments/assets/eab56bb1-c6dc-4b5a-a67f-3921a9b954fa" />

## **Étape 8 : Tester git reset sur un fichier d’expérimentation**

Cette étape a permis de tester les différentes formes de la commande `git reset` sur un fichier d’expérimentation. Après plusieurs commits successifs sur le fichier `reset_test.txt`, les modes `--soft`, `mixed` et `--hard` ont été appliqués afin d’observer leurs effets sur l’historique, l’index et le répertoire de travail. Le reset soft conserve les modifications en staging, le reset mixed les place dans l’espace de travail, tandis que le reset hard restaure complètement l’état précédent. Cette manipulation met en évidence l’impact de chaque type de reset dans un contexte de gestion d’expérimentations.

<img width="1724" height="859" alt="image" src="https://github.com/user-attachments/assets/08731eab-7dae-45b5-934d-3b97bb4edfd2" />

<img width="1690" height="852" alt="image" src="https://github.com/user-attachments/assets/b4192270-3427-40dc-957a-0bc8d39a1739" />

<img width="1716" height="187" alt="image" src="https://github.com/user-attachments/assets/6ec867f1-8a71-4d4b-bc33-4ef1d077488e" />

## **Étape 9 : Annuler un commit avec git revert**

Lors de cette étape, un changement non souhaité a été volontairement introduit dans le fichier `src/api.py` puis validé par un commit. La commande `git revert HEAD` a ensuite été utilisée afin d’annuler ce commit sans modifier l’historique du projet. Cette action a généré un nouveau commit inversant automatiquement les changements précédents. La vérification du fichier a confirmé la suppression du contenu indésirable, illustrant ainsi l’utilisation correcte de `git revert` pour corriger une erreur en environnement collaboratif.

<img width="1735" height="643" alt="image" src="https://github.com/user-attachments/assets/e052b53d-d7be-4e79-9917-9624e343cc8d" />

<img width="1729" height="917" alt="image" src="https://github.com/user-attachments/assets/eb888816-b2b7-4e58-ac37-ebdfb2f068a1" />

## **Étape 10 : Rebase d’une branche feature sur la branche principale**

Une branche de fonctionnalité a été créée afin de modifier le paramètre `last_n` du module de monitoring. Pendant ce temps, un nouveau commit a été ajouté sur la branche principale. La branche feature a ensuite été rebasée sur la branche principale, ce qui a permis de repositionner le commit de fonctionnalité après les derniers changements du projet. Le rebase s’est déroulé avec succès et l’historique Git est resté linéaire et clair.

<img width="1728" height="84" alt="image" src="https://github.com/user-attachments/assets/db34a68e-0912-4197-846c-3745760b2eb5" />

<img width="1726" height="661" alt="image" src="https://github.com/user-attachments/assets/2a7a8d98-c7d5-4086-8d5f-edc435c518bd" />

<img width="1722" height="367" alt="image" src="https://github.com/user-attachments/assets/ecb00757-839a-4f55-ba0d-3619c5b231dd" />
