# Module storage

Bucket S3 avec versioning, chiffrement, accès public bloqué et règles de cycle de vie.

## Utilisation

```hcl
module "storage" {
  source = "../../modules/storage"

  name_prefix   = local.name_prefix
  create_bucket = var.storage_create_bucket
  force_destroy = var.storage_force_destroy
}
```

## Entrées

| Nom | Description | Type | Requis |
|---|---|---|---|
| `name_prefix` | Prefixe de nommage des ressources (<projet>-<environnement>) | `string` | oui |
| `bucket_name` | Nom du bucket. Si null, il est construit a partir du prefixe, de l'ID de compte et de la region | `string` | non |
| `create_bucket` | true : Terraform cree le bucket. false : le bucket existe deja (cree a la main) et Terraform ne gere que ses reglages | `bool` | non |
| `force_destroy` | Autorise la suppression du bucket meme s'il contient des objets (true en dev/test) | `bool` | non |
| `noncurrent_version_expiration_days` | Duree de conservation des anciennes versions d'objets, en jours | `number` | non |
| `logs_expiration_days` | Duree de conservation des objets du prefixe logs/, en jours | `number` | non |

## Sorties

| Nom | Description |
|---|---|
| `bucket_name` | Nom du bucket S3 |
| `bucket_arn` | ARN du bucket S3 |

## Exigences

Terraform >= 1.10.0 et fournisseur AWS. Voir versions.tf pour les versions exactes.
