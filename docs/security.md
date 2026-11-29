# Choix de sécurité

## Réseau et accès

- Le Load Balancer est le seul composant exposé à Internet (HTTP 80 et HTTPS 443 ouverts sur son Security Group).
- Les instances n'acceptent le trafic web que depuis le Security Group du Load Balancer.
- La base de données n'accepte les connexions MySQL (3306) que depuis le Security Group applicatif et n'a aucune sortie.
- RDS est dans des sous-réseaux privés dédiés, sans route vers Internet, avec `publicly_accessible = false`.
- Aucun port SSH n'est ouvert. L'accès administratif prévu passe par AWS Systems Manager (Session Manager) via le profil d'instance, selon les droits du compte.
- IMDSv2 est obligatoire sur les instances (`http_tokens = required`).

## Secrets

- Aucun mot de passe ni clé d'accès dans Git. Le mot de passe RDS est généré et stocké par AWS Secrets Manager.
- Le pipeline lit ses identifiants dans les secrets GitHub Actions, masqués dans les journaux.
- `terraform.tfvars` est ignoré par Git. Seul `terraform.tfvars.example`, sans secret, est versionné.

## Données et état Terraform

- Bucket d'état : chiffrement AES256, versioning, accès public bloqué, trafic non HTTPS refusé, un état par environnement (`dev/`, `test/`, `prod/`) et verrouillage par fichier (`use_lockfile`).
- Bucket de ressources : mêmes protections, plus règles de cycle de vie (anciennes versions supprimées après 30 jours, journaux archivés après 30 jours et supprimés après 90 jours).
- Stockage RDS chiffré.

## Pipeline

- `apply` n'est possible que depuis la branche `main`, via un lancement manuel.
- `test` et `prod` exigent une validation manuelle (Required reviewers). `prod` est limité à la branche `main`.
- L'`apply` applique exactement le plan produit par le job précédent.

## Limites liées à AWS Academy Learner Lab

Ces écarts viennent des politiques de l'organisation du compte, pas d'un choix de conception. Sur un compte standard, ils seraient corrigés comme indiqué.

| Limite | Raison | Correction sur un compte standard |
|---|---|---|
| Bucket d'état créé avec la CLI, pas avec Terraform | Une politique refuse `GetBucketObjectLockConfiguration`, lue par le provider | Créer le bucket avec Terraform |
| Bucket de ressources créé par script (`storage_create_bucket = false`) | Même politique | `storage_create_bucket = true` |
| Profil `LabInstanceProfile` au lieu d'un rôle dédié | Création de rôles IAM bloquée | `create_iam_role = true` (rôle limité à SSM) |
| Identifiants temporaires dans les secrets GitHub | Pas de fournisseur OIDC possible | Fédération OIDC GitHub vers un rôle IAM |
| HTTP uniquement | Pas de certificat ACM | Renseigner `certificate_arn` : le module active HTTPS et redirige HTTP |

## Remarque sur le chiffrement du volume racine

Lors du premier déploiement, les instances lancées par l'Auto Scaling Group ont été terminées avec `Client.InternalError` alors que leur volume racine était chiffré. Le déploiement a abouti avec `encrypt_volumes = false`, puis un second déploiement avec des volumes chiffrés a fonctionné sans modification. La cause du premier échec n'est donc pas établie (propagation du rôle de service Auto Scaling ou de la clé KMS au premier lancement, par exemple). L'option `encrypt_volumes` reste disponible, avec le chiffrement activé par défaut.
