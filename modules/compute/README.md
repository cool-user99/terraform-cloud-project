# Module compute

Launch Template, user_data nginx, Auto Scaling Group et politique de suivi du CPU.

## Utilisation

```hcl
module "compute" {
  source = "../../modules/compute"

  name_prefix           = local.name_prefix
  tags                  = local.common_tags
  private_subnet_ids    = module.network.private_app_subnet_ids
  app_sg_id             = module.security.app_sg_id
  instance_profile_name = module.security.instance_profile_name
  target_group_arn      = module.load_balancer.target_group_arn
  instance_type         = var.instance_type
  min_size              = var.min_size
  max_size              = var.max_size
  encrypt_volumes       = var.encrypt_volumes
}
```

## Entrées

| Nom | Description | Type | Requis |
|---|---|---|---|
| `name_prefix` | Prefixe de nommage des ressources (<projet>-<environnement>) | `string` | oui |
| `tags` | Tags communs appliques aux instances et aux volumes | `map(string)` | non |
| `private_subnet_ids` | Sous-reseaux prives applicatifs de l'Auto Scaling Group | `list(string)` | oui |
| `app_sg_id` | Security Group des instances applicatives | `string` | oui |
| `instance_profile_name` | Nom du profil d'instance associe aux instances | `string` | oui |
| `target_group_arn` | ARN du Target Group du Load Balancer | `string` | oui |
| `instance_type` | Type d'instance EC2 | `string` | non |
| `min_size` | Nombre minimal d'instances | `number` | non |
| `max_size` | Nombre maximal d'instances | `number` | non |
| `cpu_target` | Cible de CPU moyen (pourcentage) pour la politique de scaling | `number` | non |
| `encrypt_volumes` | Chiffre le volume racine des instances (false si le compte ne donne pas acces a KMS a l'Auto Scaling) | `bool` | non |

## Sorties

| Nom | Description |
|---|---|
| `asg_name` | Nom de l'Auto Scaling Group |
| `launch_template_id` | Identifiant du Launch Template |

## Exigences

Terraform >= 1.10.0 et fournisseur AWS. Voir versions.tf pour les versions exactes.
