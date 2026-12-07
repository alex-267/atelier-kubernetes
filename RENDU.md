# Rendu — Atelier Kubernetes

> Complétez ce fichier au fil de l'atelier, puis faites un commit et un push (voir la section « Rendu » du README).

**Nom / Prénom :** Alex Yao
**Groupe :**

---

## Exercice 1 — Cluster

1. Combien de nœuds affiche `kubectl get nodes` ? Quel est le rôle de chacun ?
   > kubectl get nodes affiche 3 nœuds : k3d-lab-server-0 (rôle control-plane) et deux workers (k3d-lab-agent-0 et k3d-lab-agent-1, sans rôle spécifique <none>).
   > Dans docker ps, chaque nœud correspond à un conteneur Docker faisant tourner rancher/k3s:v1.35.5-k3s1, accompagné d'un 4ᵉ conteneur utilitaire k3d-lab-serverlb (ghcr.io/k3d-io/k3d-proxy:5.9.0) qui joue le rôle de load balancer.
2. Que montre `docker ps` ? Qu'est-ce qu'un « nœud » dans k3d, concrètement ?
   > docker ps montre 4 conteneurs Docker en cours d'exécution : 3 conteneurs basés sur l'image rancher/k3s:v1.35.5-k3s1 (k3d-lab-server-0, k3d-lab-agent-0, k3d-lab-agent-1) et 1 conteneur k3d-lab-serverlb (ghcr.io/k3d-io/k3d-proxy:5.9.0) servant de load balancer. Concrètement, dans k3d, un nœud Kubernetes est un simple conteneur Docker qui exécute une instance légère de Kubernetes (k3s).

## Exercice 2 — Premier déploiement

3. Quels objets Kubernetes ont été créés par `kubectl create deployment` ? (indice : `kubectl get all`)
   > La commande kubectl create deployment a créé trois objets liés en cascade :
   > Un Deployment (deployment.apps/web), qui définit l'état désiré de l'application (replicas: 1, image nginx).
   > Un ReplicaSet (replicaset.apps/web-68d995574f), créé automatiquement par le Deployment pour garantir qu'il y ait toujours exactement 1 pod actif.
   > Un Pod (pod/web-68d995574f-bgsfh), créé par le ReplicaSet et hébergeant le conteneur nginx.
   > (Note : service/web a quant à lui été créé par la commande suivante kubectl expose).
4. Vous avez supprimé le pod `web-...` : que s'est-il passé, et pourquoi ?
   > Dès que le pod a été supprimé, un nouveau pod avec un nouveau nom (web-68d995574f-bgsfh) a été immédiatement recréé et démarré. Cela s'explique par la boucle de réconciliation de Kubernetes : le ReplicaSet surveille en permanence l'état réel du cluster et le compare à l'état désiré (1 pod). Constatant qu'il y avait 0 pod actif au lieu de 1, il en a automatiquement recréé un nouveau.

## Exercice 3 — Modifier un conteneur en direct

5. Après suppression du pod, votre message « Bienvenue... » a-t-il survécu ? Pourquoi ?
   > Non, le message n'a pas survécu : après la suppression et la recréation du pod, le site affiche à nouveau la page par défaut Welcome to nginx!. Cela s'explique par le fait que le système de fichiers d'un conteneur est éphémère : le nouveau pod a été instancié à partir de l'image nginx d'origine, ce qui a effacé toutes les modifications effectuées directement à l'intérieur du conteneur précédent.
6. Pourquoi le `port-forward` a-t-il cessé de fonctionner après la suppression du pod ?
   > Même s'il est ciblé via le Service (svc/web), kubectl port-forward établit en réalité un tunnel réseau direct vers un seul pod précis sélectionné derrière ce Service. Dès que ce pod est supprimé, la connexion avec le conteneur est rompue (lost connection to pod) et le processus port-forward s'arrête.

## Exercice 4 — Déclaratif

7. Quelle différence entre `kubectl create` et `kubectl apply` ?
   > kubectl create est une commande impérative : elle demande à Kubernetes de créer une ressource neuve. Si la ressource existe déjà, la commande échoue (AlreadyExists).
   > kubectl apply est une commande déclarative : elle lit l'état désiré dans des fichiers YAML (versionnables dans Git) et crée la ressource si elle n'existe pas ou la met à jour en calculant les différences si elle existe déjà.
8. À quoi sert le `selector` d'un Service ? Que se passe-t-il s'il ne correspond à aucun pod ?
   > Le selector permet au Service d'identifier dynamiquement les pods cibles vers lesquels router le trafic en filtrant sur leurs labels (ici app: site). S'il ne correspond à aucun pod, le Service reste actif mais sa liste d'Endpoints (kubectl get endpoints site) est vide : le trafic envoyé au Service n'est routé vers aucun conteneur et les requêtes échouent.

## Exercice 5 — Scaling & mises à jour

9. Sur quels nœuds se trouvent vos 3 réplicas ? Collez la sortie de `kubectl get pods -l app=site -o wide`.
   ```
   NAME                    READY   STATUS    RESTARTS   AGE     IP          NODE               NOMINATED NODE   READINESS GATES
   site-5cc664db9c-cpbxb   1/1     Running   0          2m20s   10.42.0.7   k3d-lab-agent-0    <none>           <none>
   site-5cc664db9c-mh9qx   1/1     Running   0          2m14s   10.42.1.9   k3d-lab-agent-1    <none>           <none>
   site-5cc664db9c-xhfmj   1/1     Running   0          2m7s    10.42.2.6   k3d-lab-server-0   <none>           <none>
   ```
10. Avec l'image `nginx:9.99`, quel statut avait le pod ? Quelle commande vous a donné la cause ?
    > Statut du pod : ErrImagePull (puis ImagePullBackOff après plusieurs tentatives infructueuses).
    > Commande de diagnostic : kubectl describe pod site-fc576997-6hph8 (ou kubectl describe pod -l app=site), dont la section Events indique l'échec du téléchargement de l'image (Failed to pull image "nginx:9.99": ... manifest for nginx:9.99 not found).
11. Pendant la panne, le site restait-il accessible ? Pourquoi ?
    > Oui, le site restait entièrement accessible dans le cluster (note : le port-forward s'était arrêté lors de la rotation précédente, il suffisait de le relancer vers svc/site pour l'afficher). Lors d'un Rolling Update, Kubernetes applique une stratégie de mise à jour progressive (maxUnavailable: 25%) et conserve les anciens pods sains (1/1 Running) actifs tant que le nouveau pod n'est pas passé à l'état Ready. Le Service continue donc de router le trafic vers les 3 réplicas fonctionnels sans aucune interruption de service.

## Exercice 6 — Portainer & Mario

12. URL publique de votre Mario :
    > https://vigilant-space-waddle-wrrv975jg799c56g6-8585.app.github.dev/
13. Retrouvez le Deployment `mario` en ligne de commande. Portainer et `kubectl` parlent-ils au même composant ? Lequel ?
    > On retrouve bien le déploiement via la commande kubectl get deploy mario. Oui, Portainer et kubectl communiquent exactement avec le même composant : l'API Server de Kubernetes (kube-apiserver) situé sur le nœud control plane (k3d-lab-server-0). Portainer agit simplement comme un client graphique (interface web) qui interroge l'API Kubernetes, au même titre que kubectl en ligne de commande.

## Bonus (facultatif)

14. Bonus réalisés et remarques :
    > Tous les bonus (A, B, C et D) ont été réalisés :
    >
    > - **Bonus A (Ingress) :** Contrairement à `kubectl port-forward` qui se lie à un pod unique et rompt la connexion dès sa suppression, l'Ingress Controller **Traefik** s'appuie sur le **Service** `site`. Lorsqu'un pod est supprimé, Traefik redirige automatiquement le trafic vers les réplicas restants : le site reste accessible sans aucune interruption sur le port **8081**.
    > - **Bonus B (Probes et ressources) :** Si la `readinessProbe` pointe vers `/nope`, Nginx répond par une erreur HTTP `404`. Le conteneur démarre (`Running`), mais le pod reste bloqué à **`0/1 Ready`** : Kubernetes retire son adresse IP des *Endpoints* du Service `site` afin qu'il ne reçoive aucun trafic tant qu'il n'est pas prêt. Les `requests` et `limits` permettent quant à elles de garantir et plafonner la consommation CPU/RAM de chaque conteneur.
    > - **Bonus C (Maintenance d'un nœud — `drain` / `uncordon`) :**
    >   - Lors du `kubectl drain k3d-lab-agent-0`, le nœud est marqué `SchedulingDisabled` et ses pods sont évacués puis recréés sur les autres nœuds disponibles (`k3d-lab-agent-1` et `k3d-lab-server-0`).
    >   - Après `kubectl uncordon k3d-lab-agent-0`, le nœud redevient planifiable, mais **les pods ne reviennent pas tout seuls** : Kubernetes ne déplace pas des pods sains déjà en cours d'exécution. Seuls de futurs pods (lors d'un scaling, d'un redéploiement ou d'une panne) seront de nouveau planifiés dessus.
    > - **Bonus D (Namespaces) :** Le déploiement dans le namespace `prod` (`kubectl apply -n prod -f k8s/site/`) crée une seconde pile applicative totalement isolée (Deployment, Service, ConfigMap et Pods) avec les mêmes noms que dans `default`, sans conflit, et clairement séparée dans l'interface de Portainer.

---

**Score obtenu avec `./scripts/check.sh` :** ... / ...
```
./scripts/check.sh

Exercice 1 — Cluster
  ✔ Le cluster k3d 'lab' existe
  ✔ 3 nœuds sont Ready (1 server + 2 agents)
  ✔ Le port 8081 est relié au load balancer

Exercice 2 — Premier déploiement
  ✔ Le Deployment 'web' est disponible
  ✔ Le Service 'web' existe

Exercice 4 — Déclaratif
  ✔ Les TODO des manifestes k8s/site/ sont complétés
  ✔ Le Deployment 'site' est disponible
  ✔ 'site' utilise la ConfigMap 'site-html'
  ✔ Le Service 'site' a des endpoints

Exercice 5 — Scaling & mises à jour
  ✔ 'site' a au moins 3 réplicas prêts
  ✔ Les pods 'site' sont répartis sur ≥ 2 nœuds
  ✔ L'image de 'site' est versionnée (nginx:x.y)
  ✔ Au moins une mise à jour a été déployée

Exercice 6 — Portainer & Mario
  ✔ Portainer est disponible
  ✔ Le Deployment 'mario' est disponible

Bonus
  ✔ A — L'Ingress 'site' répond sur le port 8081
  ✔ B — 'site' a une readinessProbe
  ✔ B — 'site' a des limites de ressources

Score : 18 / 18  (l'exercice 3 n'est pas vérifiable automatiquement)
@alex-267 ➜ /workspaces/atelier-kubernetes (main) $ 
```