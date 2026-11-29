# Module database

RDS MySQL dans les sous-réseaux privés, mot de passe géré par Secrets Manager.

## Utilisation

```hcl
module "database" {
  source = "../../modules/database"

  name_prefix           = local.name_prefix
  private_db_subnet_ids = module.network.private_db_subnet_ids
  db_sg_id              = module.security.db_sg_id
  db_instance_class     = var.db_instance_class
  multi_az              = var.db_multi_az
  skip_final_snapshot   = var.db_skip_final_snapshot
  use_secrets_manager   = var.db_use_secrets_manager
}
```

## Entrées

| Nom | Description | Type | Requis |
|---|---|---|---|
| `name_prefix` | Prefixe de nommage des ressources (<projet>-<environnement>) | `string` | oui |
| `private_db_subnet_ids` | Sous-reseaux prives dedies a la base de donnees | `list(string)` | oui |
| `db_sg_id` | Security Group de la base de donnees | `string` | oui |
| `db_instance_class` | Classe d'instance RDS | `string` | non |
| `engine_version` | Version majeure de MySQL | `string` | non |
| `allocated_storage` | Stockage alloue en Go | `number` | non |
| `db_name` | Nom de la base creee a l'initialisation | `string` | non |
| `db_username` | Nom de l'utilisateur administrateur | `string` | non |
| `multi_az` | Deploiement Multi-AZ (haute disponibilite, cout double) | `bool` | non |
| `backup_retention_period` | Duree de conservation des sauvegardes automatiques en jours | `number` | non |
| `skip_final_snapshot` | Ne pas creer de snapshot final a la destruction (true en dev/test) | `bool` | non |
| `deletion_protection` | Protection contre la suppression de la base | `bool` | non |
| `use_secrets_manager` | true : mot de passe genere et stocke par AWS Secrets Manager. false : mot de passe genere par Terraform (present uniquement dans l'etat chiffre) | `bool` | non |

## Sorties

| Nom | Description |
|---|---|
| `db_endpoint` | Point d'acces de la base (hote:port) |
| `db_address` | Nom d'hote de la base |
| `db_port` | Port de la base |
| `db_secret_arn` | ARN du secret Secrets Manager contenant le mot de passe (null si use_secrets_manager = false) |

## Exigences

Terraform >= 1.10.0 et fournisseur AWS. Voir versions.tf pour les versions exactes.
