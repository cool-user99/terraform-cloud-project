# Estimation des coûts

Environnement `dev`, région us-east-1, tarifs à la demande. Ce sont des ordres de grandeur à confirmer avec le calculateur de prix AWS avant tout budget.

| Ressource | Tarif | Par heure | Par mois (730 h) |
|---|---|---|---|
| NAT Gateway | 0,045 $/h + 0,045 $/Go traité | 0,045 $ | environ 33 $ |
| Application Load Balancer | environ 0,0225 $/h + LCU | environ 0,023 $ | environ 16 $ |
| 2 instances t3.micro | 0,0104 $/h chacune | 0,021 $ | environ 15 $ |
| RDS db.t3.micro MySQL + 20 Go | environ 13 $/mois + stockage | environ 0,02 $ | environ 15 $ |
| 3 adresses IPv4 publiques (NAT, ALB) | 0,005 $/h chacune | 0,015 $ | environ 11 $ |
| S3, Secrets Manager | négligeable à ce volume | - | moins de 1 $ |
| Total | | environ 0,12 $ | environ 90 $ |

## Ressources qui génèrent des coûts

Les postes dominants sont la NAT Gateway, l'ALB, RDS et les instances EC2. Le VPC, les sous-réseaux, les Security Groups, l'Internet Gateway et le bucket d'état ne coûtent presque rien.

## Réduire et maîtriser

- Une seule NAT Gateway en dev et test (`single_nat_gateway = true`), une par zone en prod.
- RDS en une seule zone en dev et test (`db_multi_az = false`), Multi-AZ en prod.
- Instances minimales (`t3.micro`, `min_size = 2`).
- Détruire l'environnement de test dès la démonstration terminée : `terraform destroy`.
- Un test complet de `dev` (déploiement, tests, destruction) dure environ une à deux heures, soit moins de 0,50 $.
- La production (Multi-AZ, deux NAT Gateways) coûte sensiblement plus. Elle n'a pas été déployée.
