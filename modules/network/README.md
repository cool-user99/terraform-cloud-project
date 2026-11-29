# Module network

VPC, six sous-réseaux sur deux zones, Internet Gateway, NAT Gateway et routage.

## Utilisation

```hcl
module "network" {
  source = "../../modules/network"

  name_prefix        = local.name_prefix
  vpc_cidr           = var.vpc_cidr
  azs                = local.azs
  enable_nat_gateway = var.enable_nat_gateway
  single_nat_gateway = var.single_nat_gateway
}
```

## Entrées

| Nom | Description | Type | Requis |
|---|---|---|---|
| `name_prefix` | Prefixe de nommage des ressources (<projet>-<environnement>) | `string` | oui |
| `vpc_cidr` | Bloc CIDR du VPC | `string` | non |
| `azs` | Zones de disponibilite utilisees (au moins deux) | `list(string)` | oui |
| `public_subnet_cidrs` | CIDR des sous-reseaux publics (un par zone) | `list(string)` | non |
| `private_app_subnet_cidrs` | CIDR des sous-reseaux prives applicatifs (un par zone) | `list(string)` | non |
| `private_db_subnet_cidrs` | CIDR des sous-reseaux prives de base de donnees (un par zone) | `list(string)` | non |
| `enable_nat_gateway` | Cree une NAT Gateway pour la sortie Internet des sous-reseaux applicatifs | `bool` | non |
| `single_nat_gateway` | Une seule NAT Gateway partagee (economique) au lieu d'une par zone | `bool` | non |

## Sorties

| Nom | Description |
|---|---|
| `vpc_id` | Identifiant du VPC |
| `vpc_cidr` | Bloc CIDR du VPC |
| `public_subnet_ids` | Identifiants des sous-reseaux publics |
| `private_app_subnet_ids` | Identifiants des sous-reseaux prives applicatifs |
| `private_db_subnet_ids` | Identifiants des sous-reseaux prives de base de donnees |
| `nat_public_ips` | Adresses IP publiques des NAT Gateways |

## Exigences

Terraform >= 1.10.0 et fournisseur AWS. Voir versions.tf pour les versions exactes.
