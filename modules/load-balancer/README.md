# Module load-balancer

Application Load Balancer, Target Group, health check et listeners HTTP et HTTPS optionnel.

## Utilisation

```hcl
module "load_balancer" {
  source = "../../modules/load-balancer"

  name_prefix       = local.name_prefix
  vpc_id            = module.network.vpc_id
  public_subnet_ids = module.network.public_subnet_ids
  alb_sg_id         = module.security.alb_sg_id
  certificate_arn   = var.certificate_arn
}
```

## Entrées

| Nom | Description | Type | Requis |
|---|---|---|---|
| `name_prefix` | Prefixe de nommage des ressources (<projet>-<environnement>) | `string` | oui |
| `vpc_id` | Identifiant du VPC | `string` | oui |
| `public_subnet_ids` | Sous-reseaux publics dans lesquels deployer le Load Balancer | `list(string)` | oui |
| `alb_sg_id` | Security Group du Load Balancer | `string` | oui |
| `app_port` | Port HTTP des instances applicatives | `number` | non |
| `health_check_path` | Chemin utilise par le health check du Target Group | `string` | non |
| `certificate_arn` | ARN d'un certificat ACM. Si defini, un listener HTTPS est cree et HTTP redirige vers HTTPS | `string` | non |
| `enable_deletion_protection` | Protection contre la suppression du Load Balancer | `bool` | non |

## Sorties

| Nom | Description |
|---|---|
| `alb_dns_name` | Nom DNS du Load Balancer |
| `alb_arn` | ARN du Load Balancer |
| `alb_arn_suffix` | Suffixe ARN du Load Balancer (metriques CloudWatch, politique de scaling) |
| `target_group_arn` | ARN du Target Group a associer a l'Auto Scaling Group |
| `target_group_arn_suffix` | Suffixe ARN du Target Group (metriques CloudWatch, politique de scaling) |

## Exigences

Terraform >= 1.10.0 et fournisseur AWS. Voir versions.tf pour les versions exactes.
