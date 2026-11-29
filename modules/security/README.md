# Module security

Security Groups du Load Balancer, de l'application et de la base, plus rôle IAM optionnel.

## Utilisation

```hcl
module "security" {
  source = "../../modules/security"

  name_prefix           = local.name_prefix
  vpc_id                = module.network.vpc_id
  create_iam_role       = var.create_iam_role
  instance_profile_name = var.instance_profile_name
}
```

## Entrées

| Nom | Description | Type | Requis |
|---|---|---|---|
| `name_prefix` | Prefixe de nommage des ressources (<projet>-<environnement>) | `string` | oui |
| `vpc_id` | Identifiant du VPC dans lequel creer les Security Groups | `string` | oui |
| `app_port` | Port HTTP des instances applicatives | `number` | non |
| `db_port` | Port de la base de donnees (3306 pour MySQL) | `number` | non |
| `create_iam_role` | Cree un role IAM et un profil d'instance (impossible sur AWS Academy Learner Lab) | `bool` | non |
| `instance_profile_name` | Nom du profil d'instance existant utilise si create_iam_role = false | `string` | non |

## Sorties

| Nom | Description |
|---|---|
| `alb_sg_id` | Security Group du Load Balancer |
| `app_sg_id` | Security Group des instances applicatives |
| `db_sg_id` | Security Group de la base de donnees |
| `instance_profile_name` | Nom du profil d'instance a associer au Launch Template |

## Exigences

Terraform >= 1.10.0 et fournisseur AWS. Voir versions.tf pour les versions exactes.
