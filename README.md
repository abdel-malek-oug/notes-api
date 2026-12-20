# Questions du compte rendu

## 1. Pourquoi un StatefulSet pour PostgreSQL et un Deployment pour l'API ?

PostgreSQL a besoin d'une identité stable et d'un stockage persistant pour conserver ses données après un redémarrage. Le StatefulSet répond à ces besoins. L'API est sans état, car ses données sont stockées dans PostgreSQL. Un Deployment permet donc de remplacer ses Pods et d'augmenter le nombre de réplicas facilement.

## 2. À quoi sert le Service headless ? Quel nom DNS le Pod de la base reçoit-il ?

Un Service headless ne possède pas d'adresse ClusterIP. Il permet d'accéder directement aux Pods grâce à leur nom DNS. Dans mon projet, le Pod PostgreSQL reçoit le nom DNS suivant :

postgres-0.postgres.tp-etudiant02.svc.cluster.local

## 3. Qu'est-ce qui rend le Job d'initialisation idempotent ?

Le script SQL utilise CREATE TABLE IF NOT EXISTS pour éviter de recréer les tables existantes et ON CONFLICT DO NOTHING pour éviter les insertions en double. Le Job peut donc être exécuté plusieurs fois sans créer de doublons.

## 4. Pourquoi taguer l'image avec le hash du commit plutôt qu'utiliser uniquement latest ?

Le hash permet d'identifier précisément le code source utilisé pour construire une image. Cela facilite le suivi des versions et le rollback. Le tag latest peut changer à chaque construction, ce qui rend plus difficile l'identification de la version déployée.

## 5. Pourquoi le rollback est-il dans finally, et pourquoi ne faut-il pas faire de rollback si le build échoue ?

La section finally permet d'exécuter la Task de rollback même si une Task principale du pipeline échoue. Si le build échoue avant le déploiement, l'ancienne version reste en place. Il n'est donc pas nécessaire de faire un rollback.

## 6. Pourquoi la v2 doit-elle être compatible avec le schéma de la v1 ?

Dans les stratégies Blue/Green et Canary, les deux versions peuvent fonctionner simultanément avec la même base PostgreSQL. Une modification incompatible du schéma pourrait empêcher la v1 de fonctionner et rendre le retour arrière impossible.

## 7. Comparaison des stratégies de déploiement

| Critère | Rolling Update | Blue/Green | Canary |
|---|---|---|---|
| Coupure | Limitée | Généralement aucune | Généralement aucune |
| Coût en ressources | Faible | Élevé | Intermédiaire |
| Risque | Progressif | Test avant bascule, puis bascule totale | Limité à une partie du trafic |
| Retour arrière | Redéploiement de l'ancienne version | Rapide par changement de sélecteur | Rapide par modification des poids avant promotion |

## 8. Pourquoi Gunicorn utilise-t-il un seul worker et plusieurs threads ?

Un seul worker permet de conserver des métriques Prometheus cohérentes dans un même processus, sans configuration multiprocess supplémentaire. Les threads permettent de traiter plusieurs requêtes simultanément, notamment pendant les accès à PostgreSQL.

## 9. Pourquoi alerter sur un taux d'erreurs plutôt que sur un nombre d'erreurs ? À quoi sert for ?

Le taux d'erreurs tient compte du nombre total de requêtes. Il est donc plus représentatif de l'état de l'application qu'un simple nombre d'erreurs. Le paramètre for permet de déclencher une alerte uniquement lorsque la condition reste vraie pendant une durée définie, afin d'éviter les alertes causées par des problèmes temporaires.

## 10. Quel est l'avantage et l'inconvénient d'une readinessProbe qui vérifie la base de données ?

L'avantage est que les Pods qui ne peuvent pas accéder à PostgreSQL sont retirés des endpoints disponibles du Service. Cela évite de leur envoyer du trafic lorsqu'ils ne peuvent pas fonctionner correctement.

L'inconvénient est qu'une panne de PostgreSQL peut rendre tous les Pods de l'API indisponibles, même si leurs processus fonctionnent encore.
