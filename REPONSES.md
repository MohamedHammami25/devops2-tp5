# TP5 — Réponses

**Nom Prénom :** Hammami Mohamed

> Répondez sous chaque question. Si vous avez utilisé `scripts/rattrapage.sh`, indiquez ici pour quelle(s) partie(s) :

Je n'ai utilisé `scripts/rattrapage.sh` pour aucune partie.

## Partie 1 — Intégration continue

**Q1.** Mettez en correspondance le job Jenkins `site-cours-ci` de la séance 6 et `ci.yml` : qu'est-ce qui remplace *Provide Node & npm*, l'étape shell, la publication JUnit ? Qui fournit la machine qui exécute le job ?

- *Provide Node & npm* (`node-22`) est remplacé par l'action `actions/setup-node@v7` (Node 22 + cache npm).
- L'étape *Exécuter un script shell* est remplacée par les étapes `run:` (`npm ci`, `npm run lint`, `npm run test:unit`).
- La publication JUnit n'a pas d'équivalent explicite dans `ci.yml` : GitHub Actions affiche directement les logs de chaque étape et crée une **annotation** sur le test en échec dans le résumé du run. (On pourrait ajouter une action de publication de rapport JUnit, mais ce n'est pas nécessaire ici.)
- La machine est fournie par **GitHub** : un *runner* `ubuntu-latest`, neuf et éphémère à chaque run, indiqué par `runs-on`. Avec Jenkins, il fallait installer, héberger et maintenir soi-même le serveur et ses agents.

**Q2.** À quoi sert `cache: npm` ? Pourquoi `npm ci` et pas `npm install` en intégration continue ?

- `cache: npm` met en cache le dossier de téléchargement npm entre les runs, avec une clé calculée sur `package-lock.json`. Tant que les dépendances ne changent pas, elles ne sont pas retéléchargées : la CI est plus rapide.
- `npm ci` installe **exactement** ce que décrit `package-lock.json`, à partir d'un `node_modules` vide. Il échoue si `package.json` et le lockfile sont incohérents et ne modifie jamais le lockfile. Le résultat est reproductible et plus rapide. `npm install` peut résoudre des versions différentes et réécrire le lockfile, donc deux runs pourraient ne pas tester les mêmes dépendances.

**Q3.** Le run rouge est apparu *après* le push. Que faudrait-il configurer sur GitHub pour qu'un code rouge ne puisse jamais arriver sur `main` ?

Une **règle de protection de branche** (*branch protection rule* ou *ruleset*) sur `main` :
- interdire les push directs et exiger une **pull request** avant de fusionner ;
- exiger que les **status checks** passent (ici le job `tests` du workflow CI, qui tourne déjà sur `pull_request`) ;
- exiger que la branche soit à jour avec `main`, et appliquer la règle aussi aux administrateurs.

Ainsi un code dont les tests sont rouges ne peut pas être fusionné. (Pour ce TP on ne protège pas `main`, car le bot y pousse.)

## Partie 2 — Kubernetes

**Q4.** Deployment ou Service : lequel crée les pods, lequel leur donne une adresse ? Pourquoi le front joint-il `http://strapi:1337` et pas l'IP d'un pod ?

Le **Deployment** crée et maintient les pods (via un ReplicaSet). Le **Service** leur donne une adresse stable (IP virtuelle + nom DNS) et répartit le trafic vers les pods portant l'étiquette ciblée par son `selector`. L'IP d'un pod est éphémère : elle change à chaque recréation du pod. Le nom `strapi` est celui du Service, résolu par le DNS du cluster, et reste valable quels que soient les pods derrière.

**Q5.** Qu'avez-vous observé au démarrage de Strapi, sans `depends_on` ? Pourquoi cela finit-il par fonctionner ? À quoi sert la `readinessProbe` ?

Au premier lancement, Strapi démarre avant que PostgreSQL soit prêt : il ne peut pas s'y connecter et plante. Dans `kubectl get pods`, la colonne `RESTARTS` passe à 1 ou 2, avec parfois un état `CrashLoopBackOff`, puis le pod devient `1/1 Running`. Cela fonctionne parce que Kubernetes **redémarre** le conteneur qui échoue (avec un délai croissant) jusqu'à ce que PostgreSQL réponde : la dépendance est gérée par la réessai, pas par un ordre de démarrage. La `readinessProbe` (ici `/_health`) indique si le pod est **prêt à recevoir du trafic** : tant qu'elle échoue, le pod est retiré des destinataires du Service. Elle ne redémarre pas le pod (c'est le rôle de la `livenessProbe`).

**Q6.** Après `kubectl delete pod` sur un pod du front, puis sur `postgres-0`, que s'est-il passé ? Pourquoi les cours ont-ils survécu ?

- Pod du front supprimé : le Deployment constate 1 pod au lieu de 2 et en crée immédiatement un nouveau. Le site reste servi par l'autre pod.
- `postgres-0` supprimé : le StatefulSet le recrée avec le **même nom** et le rattache au **même PersistentVolumeClaim**.
- Les cours ont survécu parce que les données sont sur le volume persistant, dont la vie est indépendante de celle du pod. Un conteneur sans volume aurait tout perdu. Strapi se reconnecte à la base, et le site affiche toujours les 6 cours.

**Q7.** Le Secret est-il chiffré (`kubectl -n cours get secret cours-secrets -o yaml`) ? Quel est le risque d'un Secret commité dans un dépôt public ? Citez une solution.

Non : les valeurs sont seulement **encodées en base64** (`echo <valeur> | base64 -d` les restitue), ce n'est pas du chiffrement. Commité dans un dépôt public, le Secret expose les mots de passe à tout le monde, et l'historique Git les conserve même après suppression du fichier : il faut alors les considérer comme compromis et les changer. Solutions : **Sealed Secrets** (seul le cluster sait déchiffrer, on commite la version chiffrée), **SOPS** (+ age ou KMS), ou **External Secrets Operator** relié à un gestionnaire de secrets (Vault, AWS/GCP Secret Manager).

## Partie 3 — GitOps

**Q8.** Push ou pull : qui applique les manifests sur le cluster ? Pourquoi la CI n'a-t-elle besoin d'aucun accès au cluster, ni votre poste d'aucune connexion entrante ?

C'est un modèle **pull** : Argo CD, installé dans le cluster, lit Git et applique. Il n'y a ni `kubectl apply` ni Ansible qui pousse depuis l'extérieur. La CI ne fait que construire et publier l'image, puis commiter dans Git : elle n'a donc ni kubeconfig ni identifiants du cluster. Argo CD ouvre des connexions **sortantes** vers GitHub, donc le poste (minikube, derrière un NAT ou un pare-feu) n'a besoin d'aucun port ouvert vers l'extérieur. C'est aussi plus sûr : aucun accès au cluster n'est stocké chez GitHub.

**Q9.** Après `kubectl scale … --replicas=3`, que s'est-il passé ? Dans quel cas `selfHeal` est-il précieux, dans quel cas est-il gênant ?

Argo CD a détecté l'écart (3 répliques sur le cluster, 2 dans Git) et a ramené le front à **2 pods** en quelques secondes ; l'événement apparaît dans l'onglet *Events*. `selfHeal` est précieux contre les modifications manuelles accidentelles ou oubliées (hotfix jamais reporté dans Git) : il garantit que le cluster correspond à Git. Il est gênant en situation d'urgence ou de débogage, quand on veut modifier temporairement le cluster à la main (il annule le changement), ou quand un autre contrôleur gère légitimement un champ (par exemple un HPA qui ajuste `replicas`) : les deux se battent. Il faut alors passer par Git ou suspendre l'auto-sync.

**Q10.** Pourquoi a-t-on réglé l'intervalle de lecture de Git à 30 s ? Comment Argo CD serait-il prévenu d'un commit en entreprise ?

L'intervalle par défaut est de 3 minutes ; on le réduit à 30 s pour que le TP soit réactif (on voit les changements rapidement). En entreprise, on configure un **webhook** (GitHub, GitLab…) qui prévient Argo CD à chaque push et déclenche un rafraîchissement immédiat ; la lecture périodique reste un filet de sécurité. Ici le webhook est impossible, car minikube n'est pas joignable depuis Internet : on utilise donc le polling.

## Partie 4 — Release de bout en bout

**Q11.** Après le push du nouveau titre sans tag, pourquoi le site n'a-t-il pas changé ? Distinguez intégration continue, livraison continue et déploiement continu.

Un simple push ne déclenche que `ci.yml` (lint + tests) : aucune image n'est construite et `k8s/kustomization.yaml` n'est pas modifié. Argo CD ne voit donc rien de nouveau, et le cluster garde l'ancienne image.

- **Intégration continue** : à chaque changement, on intègre, construit et teste automatiquement (`ci.yml`).
- **Livraison continue** : chaque version qui passe la CI est prête à être déployée (image publiée, version écrite dans Git), mais la mise en production reste une décision humaine. Ici, c'est le **tag**.
- **Déploiement continu** : chaque changement validé part automatiquement en production, sans intervention.

Cette chaîne est donc de la livraison continue (décision par tag) avec un déploiement automatisé par Argo CD une fois la version écrite dans Git.

**Q12.** Décrivez la chaîne qui va du tag `v0.3.0` aux nouveaux pods en citant chaque job et qui fait quoi. Pourquoi le commit du bot ne relance-t-il aucun workflow ?

1. Le push du tag `v0.3.0` déclenche `release.yml`.
2. Job **`ci`** : réutilise `ci.yml` (`workflow_call`) pour lancer lint et tests. S'il est rouge, tout s'arrête.
3. Job **`image`** (après `ci`) : calcule le nom `ghcr.io/<compte en minuscules>/cours-front:0.3.0`, se connecte à GHCR avec `GITHUB_TOKEN`, construit l'image (cible `runner` de `frontend/Dockerfile`) et la pousse.
4. Job **`livrer`** (après `image`) : récupère `main`, exécute `kustomize edit set image` pour réécrire la version dans `k8s/kustomization.yaml`, puis `github-actions[bot]` commite et pousse sur `main`.
5. **Argo CD** lit Git (30 s), voit le changement dans `k8s/`, l'applique et les pods du front sont remplacés par un *rolling update*.

Le commit du bot est poussé avec le `GITHUB_TOKEN` : par conception, GitHub ne déclenche pas de nouveau workflow pour les événements créés avec ce jeton. Cela évite les boucles infinies (le commit du bot relancerait sinon la CI sur `main`).

**Q13.** `v0.3.1` : quel job a échoué, lesquels ont été ignorés ? Pourquoi le cluster n'a-t-il pas bougé ?

Le job **`ci`** a échoué (étape `npm run test:unit`, le test de tri des cours). Les jobs **`image`** et **`livrer`** ont été **ignorés** (*skipped*) à cause de `needs` : aucune image n'est publiée et aucun commit n'est fait dans `k8s/`. Le cluster ne suit que Git, et Git n'a pas changé côté `k8s/` : Argo CD n'a rien à appliquer et le cluster reste en 0.3.0. Une version cassée ne peut donc pas être livrée.

**Q14.** Rollback par `git revert` ou par le bouton *Rollback* d'Argo CD : pourquoi Git ? Que montre `git log --oneline k8s/kustomization.yaml` ?

Git est la source de vérité. Le bouton *Rollback* redéploie une ancienne version sans toucher à Git ; avec la synchronisation automatique, Argo CD le refuse, car Git dirait autre chose quelques secondes plus tard. Avec `git revert`, le retour en arrière est un **commit** : il est tracé, relu, reproductible, l'historique est conservé, et Argo CD l'applique par le flux normal. La commande `git log --oneline k8s/kustomization.yaml` montre l'historique des versions déployées : un commit par changement de version (par exemple « Livre …:0.3.0 » par le bot, puis le *Revert* qui rétablit la 0.2.0). On voit ainsi qui a changé quoi et quand.

**Q15.** Pourquoi `ImagePullBackOff` quand le package est privé ? Comment déployer depuis un registre privé ?

minikube télécharge l'image **sans identifiant**. Si le package GHCR est privé, le registre refuse le téléchargement (401/403) : le pod passe en `ErrImagePull`, puis en `ImagePullBackOff` (nouvelles tentatives à intervalles croissants). `kubectl describe pod` donne la raison exacte. Pour un registre privé, on crée un Secret de type `docker-registry` (par exemple avec un *Personal Access Token* limité à `read:packages`) et on le référence dans `imagePullSecrets` du pod ou du ServiceAccount. Ce Secret ne doit pas être commité en clair (voir Q7). L'autre solution, utilisée ici, est de rendre le package public.

## Partie 5 — Synthèse

**Q16.** Comparez la séance 6 et ce TP (Jenkins / GitHub Actions, Ansible / Argo CD, Compose / Kubernetes, Nexus / GHCR) : un avantage de chaque côté. Kustomize ou Helm : lequel pour votre application, lequel pour installer Argo CD, et pourquoi ?

| Séance 6 | Avantage | TP5 | Avantage |
|---|---|---|---|
| Jenkins | Auto-hébergé : contrôle total, accès au réseau interne, nombreux plugins | GitHub Actions | Aucun serveur à maintenir, runners fournis, workflow versionné dans le dépôt, intégré aux PR |
| Ansible | Simple, sans agent, idéal pour configurer des serveurs/VM | Argo CD | Pull, réconciliation continue, détection de dérive, `selfHeal`, rollback par Git, aucun accès cluster pour la CI |
| Compose | Léger et simple, parfait pour une seule machine et le développement | Kubernetes | Auto-guérison, réplicas, rolling updates, sondes, secrets, volumes, multi-nœuds |
| Nexus | Auto-hébergé, multi-formats (Maven, npm, Docker), registre privé sur site | GHCR | Aucun serveur, lié aux droits du dépôt et à `GITHUB_TOKEN`, gratuit pour le public |

- **Pour notre application : Kustomize.** Quelques manifests simples, un seul environnement, YAML pur et lisible, intégré à `kubectl`. La version de l'image se change en une ligne (`kustomize edit set image`), ce qui donne un diff Git clair pour le commit du bot.
- **Pour installer Argo CD : Helm** (chart officiel), ou le manifest officiel comme dans notre script. C'est une application tierce complexe, très paramétrable, distribuée en chart versionné : `values.yaml` permet de la configurer et de la mettre à jour sans éditer des centaines de lignes.

**Q17.** Les tests E2E Playwright ne font pas partie de la chaîne. Où les placeriez-vous dans une chaîne GitOps ?

Les E2E ont besoin de l'application complète (front, Strapi, PostgreSQL) et sont lents : on ne les lance pas à chaque push. Je les placerais :
1. dans `release.yml`, dans un job **`e2e`** entre `image` et `livrer` : il démarre l'image fraîchement construite avec ses dépendances (Compose ou cluster éphémère dans le runner) et bloque la livraison s'il est rouge ;
2. et/ou après le déploiement dans un environnement de préprod géré par Argo CD, via un **hook PostSync** ou un job de smoke tests ; la promotion vers la production (le commit vers le dossier ou la branche de prod) n'a lieu que si ces tests passent.