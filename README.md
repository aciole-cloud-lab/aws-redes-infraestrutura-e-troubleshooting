# AWS — Redes, Infraestrutura e Troubleshooting

Repositório de laboratórios práticos voltados à arquitetura de redes na **AWS**, isolamento de ambientes, conectividade, alta disponibilidade e diagnóstico estruturado de incidentes em infraestrutura Linux e nuvem.

## 🎯 Objetivos e Competências Demonstradas

* **Arquitetura de VPC e Segmentação:** Planejamento de blocos CIDR, criação de sub-redes públicas e privadas, *Internet Gateway*, *NAT Gateway*, tabelas de rotas e acesso seguro via *Bastion Host*.
* **Controle de Tráfego e Segurança de Rede:** Configuração de regras stateless em *Network ACLs* (NACLs) e stateful em *Security Groups*.
* **Alta Disponibilidade e Escalabilidade:** Provisionamento via **AWS CLI** de *Application Load Balancer* (ALB), *Target Groups*, *Launch Templates* e *Auto Scaling Groups* com validação sob carga.
* **Troubleshooting de Redes e Serviços:** Diagnóstico prático de falhas de conectividade entre VPCs com **VPC Flow Logs**, investigação de bloqueios de firewall/rotas e recuperação de serviços web (Apache/`httpd`) em instâncias Linux.

## 📁 Estrutura do Repositório

```text
aws-redes-infraestrutura-e-troubleshooting/
├── README.md
├── 01-vpc-arquitetura-publica-privada-bastion/
│   └── README.md
├── 02-vpc-planejamento-cidr-e-roteamento/
│   └── README.md
├── 03-troubleshooting-rede-e-servidor-web/
│   └── README.md
├── 04-alta-disponibilidade-alb-auto-scaling-cli/
│   ├── README.md
│   └── scripts-cli.sh
└── complementares/
    ├── vpc-flow-logs-troubleshooting/
    │   └── README.md
    ├── troubleshooting-instancias-ec2/
    │   └── README.md
    ├── administracao-remota-ssm/
    │   └── README.md
    └── fundamentos-ec2-linux-e-ebs/
        └── README.md
