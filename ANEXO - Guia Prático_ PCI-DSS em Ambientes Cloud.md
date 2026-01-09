# **ANEXO \- Guia Prático: PCI-DSS em Ambientes Cloud**

## **Um Manual Especializado para Implementação de Conformidade em AWS, Azure e GCP**

---

# **Índice**

1. Modelo de Responsabilidade Compartilhada  
2. AWS \- Implementação PCI-Compliant  
3. Azure \- Implementação PCI-Compliant  
4. GCP \- Implementação PCI-Compliant  
5. Containers e Kubernetes  
6. Serverless e PCI-DSS  
7. Multi-Cloud e Hybrid Cloud  
8. Ferramentas de Compliance Automation  
9. Checklist de Auditoria Cloud

---

# **1\. Modelo de Responsabilidade Compartilhada**

## **Conceito Fundamental**

Em ambientes cloud, a responsabilidade pela segurança é **dividida** entre o provedor (AWS/Azure/GCP) e você (cliente).

### **Princípio Geral**

```text
┌─────────────────────────────────────────────────────────┐  
│           RESPONSABILIDADE DO CLIENTE                   │  
│  "Segurança NA Nuvem"                                   │ 
│                                                         │  
│  • Dados do cliente (PAN, CVV, dados pessoais)          │  
│  • Aplicações e código                                  │  
│  • Identidade e acesso (IAM)                            │  
│  • Configuração de sistemas operacionais                │  
│  • Configuração de rede (Security Groups, NACLs)        │  
│  • Criptografia de dados (em repouso e trânsito)        │  
│  • Firewall de aplicação (WAF)                          │  
└─────────────────────────────────────────────────────────┘  
                         ↕  
┌─────────────────────────────────────────────────────────┐  
│        RESPONSABILIDADE DO PROVEDOR CLOUD               │  
│  "Segurança DA Nuvem"                                   │  
│                                                         │  
│  • Hardware físico e infraestrutura                     │  
│  • Data centers e segurança física                      │  
│  • Rede física e virtualização                          │  
│  • Hypervisor e isolamento entre tenants                │  
│  • Serviços gerenciados (RDS, S3, etc.)                 │  
│  • Conformidade da infraestrutura base                  │
└─────────────────────────────────────────────────────────┘
```

---

## **Variação por Tipo de Serviço**

### **IaaS (Infrastructure as a Service)**

**Exemplo**: EC2, Virtual Machines, Compute Engine

Responsabilidade do Cliente: ████████████████░░░░ (80%)  
Responsabilidade do Cloud:   ░░░░████████████████ (20%)

Cliente gerencia:  
✅ Sistema operacional  
✅ Aplicações  
✅ Dados  
✅ Configuração de rede virtual  
✅ Firewall de host

Cloud gerencia:  
✅ Hardware  
✅ Hypervisor

✅ Infraestrutura física

---

### **PaaS (Platform as a Service)**

**Exemplo**: Elastic Beanstalk, App Service, Cloud Run

Responsabilidade do Cliente: ████████░░░░░░░░░░░░ (40%)  
Responsabilidade do Cloud:   ░░░░░░░░████████████ (60%)

Cliente gerencia:  
✅ Aplicação e código  
✅ Dados  
✅ Identidade e acesso

Cloud gerencia:  
✅ Runtime environment  
✅ Sistema operacional  
✅ Patches de SO

✅ Rede subjacente

---

### **SaaS (Software as a Service)**

**Exemplo**: Salesforce, Office 365, Workday

Responsabilidade do Cliente: ████░░░░░░░░░░░░░░░░ (20%)  
Responsabilidade do Cloud:   ░░░░████████████████ (80%)

Cliente gerencia:  
✅ Dados inseridos no sistema  
✅ Usuários e permissões  
✅ Configurações de aplicação

Cloud gerencia:  
✅ Aplicação completa  
✅ Infraestrutura

✅ Segurança da plataforma

---

## **Impacto nos Requisitos PCI-DSS**

### **Requisitos Sempre de Responsabilidade do Cliente**

Independente do modelo (IaaS/PaaS/SaaS):

| Requisito | Descrição | Por Quê |
| ----- | ----- | ----- |
| **Req. 3** | Proteção de dados armazenados | Você controla os dados de cartão |
| **Req. 7** | Controle de acesso por need-to-know | Você define quem acessa o quê |
| **Req. 8** | Identificação e autenticação | Você gerencia seus usuários |
| **Req. 12** | Políticas de segurança | Governança é sua |

### **Requisitos Compartilhados**

| Requisito | Cliente | Cloud Provider |
| ----- | ----- | ----- |
| **Req. 1** \- Firewall | Security Groups, NACLs | Firewall de hypervisor, isolamento físico |
| **Req. 2** \- Hardening | Configuração de OS (IaaS), App config | Hardening de infraestrutura, patches de hypervisor |
| **Req. 4** \- Criptografia | Habilitar TLS, gerenciar certificados | Suporte a TLS em Load Balancers |
| **Req. 6** \- Código seguro | Desenvolver código seguro | Patches de serviços gerenciados |
| **Req. 10** \- Logs | Habilitar CloudTrail/Activity Logs, analisar | Logs de infraestrutura física |
| **Req. 11** \- Testes | Pen tests de aplicação | Testes de infraestrutura física |

---

## **Certificações Cloud e PCI-DSS**

### **AWS**

**AWS possui certificação PCI-DSS Level 1 Service Provider**

* **AOC da AWS**: Disponível no AWS Artifact  
* **Cobre**: Todos os serviços em escopo (EC2, RDS, S3, etc.)  
* **Não cobre**: Suas aplicações e configurações

**Como usar**:

1. Baixar AOC da AWS do AWS Artifact  
2. Incluir no seu pacote de documentação de auditoria  
3. QSA valida que você usou serviços dentro do escopo da AWS  
4. Você ainda precisa certificar SUA parte (configurações, apps, dados)

---

### **Azure**

**Microsoft Azure possui certificação PCI-DSS Level 1 Service Provider**

* **AOC da Microsoft**: Disponível no Service Trust Portal  
* **Cobre**: Azure compute, storage, networking  
* **Blueprint PCI-DSS**: Template de arquitetura PCI-compliant

**Documentos**:

* Azure PCI-DSS 3.2.1 Responsibility Matrix  
* Azure Security and Compliance Blueprint \- PCI DSS

---

### **GCP**

**Google Cloud Platform possui certificação PCI-DSS Level 1 Service Provider**

* **AOC do GCP**: Disponível no Compliance Reports Manager  
* **Cobre**: Compute Engine, Cloud Storage, GKE, etc.

---

## **Regra de Ouro para Cloud**

**"A certificação do cloud provider cobre a infraestrutura.**  
 **VOCÊ ainda precisa ser certificado para o que roda EM CIMA."**

**Analogia**: AWS certificado é como ter um data center fisicamente seguro. Você ainda precisa proteger os servidores, aplicações e dados DENTRO dele.

---

# **2\. AWS \- Implementação PCI-Compliant**

## **2.1 Arquitetura de Referência**

### **Arquitetura Completa para E-commerce PCI-Compliant**

```text
                   INTERNET  
                       │  
                       ▼  
        ┌──────────────────────────┐  
        │   Amazon CloudFront      │  ← CDN com WAF  
        │   \+ AWS WAF             │  
        └──────────┬───────────────┘  
                   │  
                   ▼  
┌──────────────────────────────────────────────────┐  
│              VPC 10.0.0.0/16                     │  
│                                                  │  
│  ┌─────────── PUBLIC SUBNETS ────────────┐       │  
│  │  10.0.1.0/24  │  10.0.2.0/24          │       │  
│  │               │                       │       │  
│  │    ┌──────────▼────────┐              │       │  
│  │    │  Application      │              │       │  
│  │    │  Load Balancer    │ ← TLS 1.2+   │       │  
│  │    │  (ALB)            │              │       │  
│  │    └──────────┬────────┘              │       │  
│  └───────────────┼─────────────────────────┘     │  
│                  │                               │  
│  ┌───────────────▼── PRIVATE SUBNETS (DMZ) ───┐  │  
│  │  10.0.10.0/24 │  10.0.11.0/24              │  │  
│  │               │                            │  │  
│  │    ┌──────────▼────────┐                   │  │  
│  │    │  Web Tier         │                   │  │  
│  │    │  (EC2 Auto Scaling│                   │  │  
│  │    │   \+ CloudWatch)  │ ← NÃO armazena    │  │  
│  │    │                   │   dados de cartão │  │  
│  │    └──────────┬────────┘                   │  │  
│  └───────────────┼────────────────────────────┘  │  
│                  │                               │  
│  ┌───────────────▼─ PRIVATE SUBNETS (CDE) ────┐│  
│  │  10.0.20.0/24 │  10.0.21.0/24             ││  
│  │               │                            ││  
│  │    ┌──────────▼────────┐                  ││  
│  │    │  Application Tier │                  ││  
│  │    │  (EC2 \+ ECS)      │ ← Processa PAN  ││  
│  │    │                   │                  ││  
│  │    └──────────┬────────┘                  ││  
│  │               │                            ││  
│  │    ┌──────────▼────────┐                  ││  
│  │    │  RDS Multi-AZ     │ ← Armazena PAN  ││  
│  │    │  (Encrypted)      │   criptografado  ││  
│  │    │  \+ Read Replicas  │                  ││  
│  │    └───────────────────┘                  ││  
│  └────────────────────────────────────────────┘│  
│                                                  │  
│  ┌─────────── ISOLATED SUBNET ─────────────┐   │  
│  │  10.0.30.0/24                            │   │  
│  │                                          │   │  
│  │    ┌──────────────────┐                 │   │  
│  │    │  Bastion Host    │ ← MFA required  │   │  
│  │    │  (Systems Mgr)   │                 │   │  
│  │    └──────────────────┘                 │   │  
│  └──────────────────────────────────────────┘   │  
└──────────────────────────────────────────────────┘
```

SERVIÇOS DE SUPORTE:  
├─ AWS KMS: Gerenciamento de chaves de criptografia  
├─ CloudTrail: Audit logs de todas as API calls  
├─ CloudWatch Logs: Logs de aplicação e sistema  
├─ GuardDuty: Detecção de ameaças  
├─ Security Hub: Centralização de alertas de segurança  
├─ Config: Compliance e configuração contínua

└─ Secrets Manager: Armazenamento de credenciais

---

## **2.2 Requisitos PCI por Serviço AWS**

### **Requisito 1: Firewall e Segmentação de Rede**

#### **Security Groups (Stateful Firewall)**

**Configuração Compliant**:

yaml  
*\# security-groups.yaml \- CloudFormation*

Resources:  
  *\# ✅ Security Group para ALB (apenas HTTPS público)*  
  ALBSecurityGroup:  
    Type: AWS::EC2::SecurityGroup  
    Properties:  
      GroupName: pci-alb-sg  
      GroupDescription: "Allow HTTPS inbound from internet"  
      VpcId: \!Ref VPC  
      SecurityGroupIngress:  
        \- IpProtocol: tcp  
          FromPort: 443  
          ToPort: 443  
          CidrIp: 0.0.0.0/0  
          Description: "HTTPS from internet"  
      SecurityGroupEgress:  
        \- IpProtocol: tcp  
          FromPort: 8080  
          ToPort: 8080  
          DestinationSecurityGroupId: \!Ref WebTierSecurityGroup  
          Description: "To web tier only"  
      Tags:  
        \- Key: pci-scope  
          Value: "out-of-scope"  
        \- Key: Name  
          Value: alb-https-only

  *\# ✅ Security Group para Web Tier (apenas do ALB)*  
  WebTierSecurityGroup:  
    Type: AWS::EC2::SecurityGroup  
    Properties:  
      GroupName: pci-web-tier-sg  
      GroupDescription: "Allow traffic only from ALB"  
      VpcId: \!Ref VPC  
      SecurityGroupIngress:  
        \- IpProtocol: tcp  
          FromPort: 8080  
          ToPort: 8080  
          SourceSecurityGroupId: \!Ref ALBSecurityGroup  
          Description: "From ALB only \- Req 1.2.1"  
      SecurityGroupEgress:  
        \- IpProtocol: tcp  
          FromPort: 3000  
          ToPort: 3000  
          DestinationSecurityGroupId: \!Ref AppTierSecurityGroup  
          Description: "To app tier only"  
      Tags:  
        \- Key: pci-scope  
          Value: "out-of-scope"

  *\# ✅ Security Group para Application Tier \- CDE*  
  AppTierSecurityGroup:  
    Type: AWS::EC2::SecurityGroup  
    Properties:  
      GroupName: pci-app-cde-sg  
      GroupDescription: "CDE Application Tier \- Restricted"  
      VpcId: \!Ref VPC  
      SecurityGroupIngress:  
        \- IpProtocol: tcp  
          FromPort: 3000  
          ToPort: 3000  
          SourceSecurityGroupId: \!Ref WebTierSecurityGroup  
          Description: "From web tier \- Req 1.2.1"  
      SecurityGroupEgress:  
        \- IpProtocol: tcp  
          FromPort: 3306  
          ToPort: 3306  
          DestinationSecurityGroupId: \!Ref RDSSecurityGroup  
          Description: "To RDS only"  
        *\# ✅ HTTPS para payment gateway externo*  
        \- IpProtocol: tcp  
          FromPort: 443  
          ToPort: 443  
          CidrIp: 0.0.0.0/0  
          Description: "To payment gateway APIs"  
      Tags:  
        \- Key: pci-scope  
          Value: "cde"  
        \- Key: data-classification  
          Value: "cardholder-data"

  *\# ✅ Security Group para RDS \- CDE*  
  RDSSecurityGroup:  
    Type: AWS::EC2::SecurityGroup  
    Properties:  
      GroupName: pci-rds-cde-sg  
      GroupDescription: "CDE Database \- Most Restricted"  
      VpcId: \!Ref VPC  
      SecurityGroupIngress:  
        \- IpProtocol: tcp  
          FromPort: 3306  
          ToPort: 3306  
          SourceSecurityGroupId: \!Ref AppTierSecurityGroup  
          Description: "From app tier only \- Req 1.3.1"  
      *\# ✅ Sem egress rules \- RDS não precisa iniciar conexões*  
      Tags:  
        \- Key: pci-scope  
          Value: "cde"  
        \- Key: data-classification  
          Value: "cardholder-data"

  *\# ✅ Security Group para Bastion Host*  
  BastionSecurityGroup:  
    Type: AWS::EC2::SecurityGroup  
    Properties:  
      GroupName: pci-bastion-sg  
      GroupDescription: "Bastion host \- Admin access with MFA"  
      VpcId: \!Ref VPC  
      SecurityGroupIngress:  
        *\# ✅ SSH apenas de IPs corporativos específicos*  
        \- IpProtocol: tcp  
          FromPort: 22  
          ToPort: 22  
          CidrIp: 203.0.113.0/24  *\# IP do escritório*  
          Description: "SSH from corporate office only \- Req 1.2.1"  
      SecurityGroupEgress:  
        \- IpProtocol: tcp  
          FromPort: 22  
          ToPort: 22  
          DestinationSecurityGroupId: \!Ref AppTierSecurityGroup  
          Description: "SSH to CDE servers"  
      Tags:  
        \- Key: pci-scope

          Value: "connected-to-cde"

**Documentação Obrigatória** (Req. 1.2.1):

markdown  
\# Justificativas de Regras de Firewall \- Security Groups

\#\# ALB Security Group (sg-alb-12345)

\#\#\# Regra Inbound \#1  
\- **\*\*Protocolo/Porta\*\***: TCP/443 (HTTPS)  
\- **\*\*Origem\*\***: 0.0.0.0/0 (Internet)  
\- **\*\*Justificativa\*\***: Aceitar conexões HTTPS de clientes para checkout  
\- **\*\*Aprovado por\*\***: CISO Maria Silva  
\- **\*\*Data\*\***: 15/01/2025  
\- **\*\*Próxima Revisão\*\***: 15/07/2025

\#\#\# Regra Outbound \#1  
\- **\*\*Protocolo/Porta\*\***: TCP/8080  
\- **\*\*Destino\*\***: sg-web-tier-67890  
\- **\*\*Justificativa\*\***: Encaminhar tráfego para web servers  
\- **\*\*Aprovado por\*\***: CISO Maria Silva  
\- **\*\*Data\*\***: 15/01/2025

\[... continuar para todas as regras ...\]

---

#### **Network ACLs (Stateless Firewall)**

**Uso para CDE**:

yaml  
*\# nacl-cde.yaml \- Network ACL para subnet CDE*

Resources:  
  CDESubnetNACL:  
    Type: AWS::EC2::NetworkAcl  
    Properties:  
      VpcId: \!Ref VPC  
      Tags:  
        \- Key: Name  
          Value: cde-subnet-nacl  
        \- Key: pci-scope  
          Value: "cde"

  *\# ✅ INBOUND: Permitir apenas de DMZ subnet*  
  NACLInboundRuleFromDMZ:  
    Type: AWS::EC2::NetworkAclEntry  
    Properties:  
      NetworkAclId: \!Ref CDESubnetNACL  
      RuleNumber: 100  
      Protocol: 6  *\# TCP*  
      RuleAction: allow  
      CidrBlock: 10.0.10.0/24  *\# DMZ subnet*  
      PortRange:  
        From: 3000  
        To: 3000

  *\# ✅ Permitir retorno de conexões estabelecidas (ephemeral ports)*  
  NACLInboundEphemeral:  
    Type: AWS::EC2::NetworkAclEntry  
    Properties:  
      NetworkAclId: \!Ref CDESubnetNACL  
      RuleNumber: 110  
      Protocol: 6  
      RuleAction: allow  
      CidrBlock: 0.0.0.0/0  
      PortRange:  
        From: 1024  
        To: 65535

  *\# ✅ DENY ALL como última regra (implícito, mas bom documentar)*  
  NACLInboundDenyAll:  
    Type: AWS::EC2::NetworkAclEntry  
    Properties:  
      NetworkAclId: \!Ref CDESubnetNACL  
      RuleNumber: 32766  
      Protocol: \-1  *\# All*  
      RuleAction: deny  
      CidrBlock: 0.0.0.0/0

  *\# ✅ OUTBOUND: Permitir para RDS subnet*  
  NACLOutboundToRDS:  
    Type: AWS::EC2::NetworkAclEntry  
    Properties:  
      NetworkAclId: \!Ref CDESubnetNACL  
      RuleNumber: 100  
      Protocol: 6  
      RuleAction: allow  
      Egress: true  
      CidrBlock: 10.0.20.0/24  *\# RDS subnet*  
      PortRange:  
        From: 3306  
        To: 3306

  *\# ✅ Permitir HTTPS para payment gateways*  
  NACLOutboundHTTPS:  
    Type: AWS::EC2::NetworkAclEntry  
    Properties:  
      NetworkAclId: \!Ref CDESubnetNACL  
      RuleNumber: 110  
      Protocol: 6  
      RuleAction: allow  
      Egress: true  
      CidrBlock: 0.0.0.0/0  
      PortRange:  
        From: 443

        To: 443

---

### **Requisito 2: Configurações Seguras**

#### **Launch Templates com Hardening**

yaml  
*\# ec2-launch-template.yaml \- Template com CIS Benchmark*

Resources:  
  CDEInstanceLaunchTemplate:  
    Type: AWS::EC2::LaunchTemplate  
    Properties:  
      LaunchTemplateName: cde-app-server-v1  
      LaunchTemplateData:  
        *\# ✅ AMI hardened com CIS Benchmark*  
        ImageId: \!Ref HardenedAMI  *\# Criado via Packer com CIS*  
          
        InstanceType: t3.medium  
          
        *\# ✅ IMDSv2 obrigatório (Req. 2.2)*  
        MetadataOptions:  
          HttpTokens: required  *\# Força IMDSv2*  
          HttpPutResponseHopLimit: 1  
          HttpEndpoint: enabled  
          InstanceMetadataTags: enabled  
          
        *\# ✅ IAM Instance Profile com mínimo privilégio*  
        IamInstanceProfile:  
          Arn: \!GetAtt CDEInstanceProfile.Arn  
          
        *\# ✅ Criptografia de volume EBS*  
        BlockDeviceMappings:  
          \- DeviceName: /dev/xvda  
            Ebs:  
              VolumeSize: 30  
              VolumeType: gp3  
              Encrypted: true  
              KmsKeyId: \!GetAtt CDEKMSKey.Arn  *\# Chave dedicada*  
              DeleteOnTermination: true  
          
        *\# ✅ Security Group restritivo*  
        SecurityGroupIds:  
          \- \!Ref AppTierSecurityGroup  
          
        *\# ✅ User Data para hardening adicional*  
        UserData:  
          Fn::Base64: \!Sub |  
            \#\!/bin/bash  
            set \-e  
              
            *\# ✅ Atualizar sistema (Req. 6.3.3)*  
            yum update \-y  
              
            *\# ✅ Alterar senha padrão ec2-user (Req. 2.2.2)*  
            echo "ec2-user:$(openssl rand \-base64 32)" | chpasswd  
              
            *\# ✅ Instalar CloudWatch Agent para logs (Req. 10\)*  
            wget https://s3.amazonaws.com/amazoncloudwatch-agent/amazon\_linux/amd64/latest/amazon-cloudwatch-agent.rpm  
            rpm \-U ./amazon-cloudwatch-agent.rpm  
              
            *\# ✅ Configurar CloudWatch Agent*  
            cat \> /opt/aws/amazon-cloudwatch-agent/etc/config.json \<\<EOF  
            {  
              "logs": {  
                "logs\_collected": {  
                  "files": {  
                    "collect\_list": \[  
                      {  
                        "file\_path": "/var/log/secure",  
                        "log\_group\_name": "/pci/cde/auth-logs",  
                        "log\_stream\_name": "{instance\_id}"  
                      },  
                      {  
                        "file\_path": "/var/log/app/access.log",  
                        "log\_group\_name": "/pci/cde/app-access",  
                        "log\_stream\_name": "{instance\_id}"  
                      }  
                    \]  
                  }  
                }  
              }  
            }  
            EOF  
              
            /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl \\  
              \-a fetch-config \\  
              \-m ec2 \\  
              \-s \\  
              \-c file:/opt/aws/amazon-cloudwatch-agent/etc/config.json  
              
            *\# ✅ Instalar e configurar auditd (Req. 10.2)*  
            yum install \-y audit  
            systemctl enable auditd  
            systemctl start auditd  
              
            *\# ✅ Configurar auditd para rastrear acesso a dados de cartão*  
            cat \>\> /etc/audit/rules.d/pci.rules \<\<EOF  
            *\# Rastrear acesso a arquivos com dados de cartão*  
            \-w /var/app/data/ \-p war \-k cardholder\_data\_access  
              
            *\# Rastrear mudanças em configuração*  
            \-w /etc/nginx/nginx.conf \-p wa \-k config\_change  
              
            *\# Rastrear comandos administrativos*  
            \-a always,exit \-F arch=b64 \-S execve \-F euid=0 \-k admin\_commands  
            EOF  
              
            service auditd restart  
              
            *\# ✅ Desabilitar serviços desnecessários (Req. 2.2.5)*  
            systemctl disable bluetooth  
            systemctl disable cups  
            systemctl disable avahi-daemon  
              
            *\# ✅ Configurar NTP para sincronização de relógios (Req. 10.4.3)*  
            yum install \-y chrony  
            systemctl enable chronyd  
            systemctl start chronyd  
              
            *\# ✅ File Integrity Monitoring com AIDE (Req. 11.5.2)*  
            yum install \-y aide  
            aide \--init  
            mv /var/lib/aide/aide.db.new.gz /var/lib/aide/aide.db.gz  
              
            *\# Criar cron para FIM diário*  
            echo "0 2 \* \* \* /usr/sbin/aide \--check" \>\> /var/spool/cron/root  
              
            *\# ✅ Registrar no Systems Manager para patch management*  
            yum install \-y amazon-ssm-agent  
            systemctl enable amazon-ssm-agent  
            systemctl start amazon-ssm-agent  
              
            *\# ✅ Sinalizar conclusão*  
            /opt/aws/bin/cfn-signal \-e $? \--stack ${AWS::StackName} \\  
              \--resource AutoScalingGroup \--region ${AWS::Region}  
          
        TagSpecifications:  
          \- ResourceType: instance  
            Tags:  
              \- Key: Name  
                Value: cde-app-server  
              \- Key: pci-scope  
                Value: "cde"  
              \- Key: data-classification  
                Value: "cardholder-data"  
              \- Key: patch-group

                Value: "critical-30days"

---

### **Requisito 3-4: Criptografia**

#### **RDS com Criptografia TDE \+ KMS**

yaml  
*\# rds-encrypted.yaml \- Banco de dados com TDE*

Resources:  
  *\# ✅ KMS Key dedicada para RDS (Req. 3.6.1.1)*  
  RDSKMSKey:  
    Type: AWS::KMS::Key  
    Properties:  
      Description: "KMS key for RDS CDE database encryption"  
      KeyPolicy:  
        Version: '2012-10-17'  
        Statement:  
          \- Sid: Enable IAM User Permissions  
            Effect: Allow  
            Principal:  
              AWS: \!Sub 'arn:aws:iam::${AWS::AccountId}:root'  
            Action: 'kms:\*'  
            Resource: '\*'  
            
          *\# ✅ Apenas RDS service pode usar a chave*  
          \- Sid: Allow RDS to use the key  
            Effect: Allow  
            Principal:  
              Service: rds.amazonaws.com  
            Action:  
              \- 'kms:Decrypt'  
              \- 'kms:DescribeKey'  
              \- 'kms:CreateGrant'  
            Resource: '\*'  
            Condition:  
              StringEquals:  
                'kms:ViaService': \!Sub 'rds.${AWS::Region}.amazonaws.com'  
            
          *\# ✅ Auditores podem visualizar mas não descriptografar*  
          \- Sid: Allow auditors to view key metadata  
            Effect: Allow  
            Principal:  
              AWS: \!GetAtt AuditorRole.Arn  
            Action:  
              \- 'kms:DescribeKey'  
              \- 'kms:GetKeyPolicy'  
              \- 'kms:ListGrants'  
            Resource: '\*'  
        
      *\# ✅ Rotação automática anual (Req. 3.6.4)*  
      EnableKeyRotation: true  
        
      Tags:  
        \- Key: pci-scope  
          Value: "cde"  
        \- Key: data-classification  
          Value: "encryption-key-cardholder-data"

  RDSKMSKeyAlias:  
    Type: AWS::KMS::Alias  
    Properties:  
      AliasName: alias/pci-rds-cde  
      TargetKeyId: \!Ref RDSKMSKey

  *\# ✅ DB Subnet Group em subnets privadas isoladas*  
  RDSSubnetGroup:  
    Type: AWS::RDS::DBSubnetGroup  
    Properties:  
      DBSubnetGroupName: pci-cde-db-subnet-group  
      DBSubnetGroupDescription: "Subnets for CDE RDS instance"  
      SubnetIds:  
        \- \!Ref PrivateSubnet1  
        \- \!Ref PrivateSubnet2  
      Tags:  
        \- Key: pci-scope  
          Value: "cde"

  *\# ✅ RDS Instance com criptografia e backup*  
  CDEDatabase:  
    Type: AWS::RDS::DBInstance  
    DeletionPolicy: Snapshot  *\# ✅ Proteção contra deleção acidental*  
    Properties:  
      DBInstanceIdentifier: pci-cde-mysql  
      DBInstanceClass: db.r5.large  
      Engine: mysql  
      EngineVersion: '8.0.35'  
      MasterUsername: admin  
      MasterUserPassword: \!Sub '{{resolve:secretsmanager:${DBPasswordSecret}:SecretString:password}}'  
        
      *\# ✅ Criptografia em repouso (Req. 3.5.1)*  
      StorageEncrypted: true  
      KmsKeyId: \!Ref RDSKMSKey  
        
      AllocatedStorage: 100  
      StorageType: gp3  
        
      *\# ✅ Multi-AZ para alta disponibilidade*  
      MultiAZ: true  
      

      *\# ✅ Backups automatiz*

Continuar

21:50

ados BackupRetentionPeriod: 30 \# 30 dias de retenção PreferredBackupWindow: "03:00-04:00" CopyTagsToSnapshot: true

 \# ✅ Logs habilitados (Req. 10.2)  
  EnableCloudwatchLogsExports:  
    \- error  
    \- general  
    \- slowquery  
    \- audit  
    
  \# ✅ Security Group restritivo  
  VPCSecurityGroups:  
    \- \!Ref RDSSecurityGroup  
  DBSubnetGroupName: \!Ref RDSSubnetGroup  
    
  \# ✅ Sem acesso público  
  PubliclyAccessible: false  
    
  \# ✅ Proteção contra deleção  
  DeletionProtection: true  
    
  \# ✅ Parâmetros de segurança  
  DBParameterGroupName: \!Ref RDSParameterGroup  
    
  Tags:  
    \- Key: pci-scope  
      Value: "cde"  
    \- Key: data-classification  
      Value: "cardholder-data"  
    \- Key: backup-required

      Value: "true"

# **✅ Parameter Group com configurações de segurança**

RDSParameterGroup: Type: AWS::RDS::DBParameterGroup Properties: Description: "PCI-compliant MySQL parameters" Family: mysql8.0 Parameters: \# ✅ Forçar TLS para conexões (Req. 4.2.1) require\_secure\_transport: '1'

   \# ✅ Log de queries lentas para análise (Req. 10.2.2)  
    slow\_query\_log: '1'  
    long\_query\_time: '2'  
      
    \# ✅ Audit plugin para rastrear acessos  
    plugin-load: 'audit\_log=audit\_log.so'  
    audit\_log\_format: JSON  
    audit\_log\_policy: ALL  
      
    \# ✅ Timeouts para prevenir conexões ociosas  
    wait\_timeout: '600'

    interactive\_timeout: '600'

# **✅ Secret no Secrets Manager para senha do DB**

DBPasswordSecret: Type: AWS::SecretsManager::Secret Properties: Name: pci-cde-db-password Description: "Master password for CDE RDS instance" GenerateSecretString: SecretStringTemplate: '{"username": "admin"}' GenerateStringKey: password PasswordLength: 32 ExcludeCharacters: '"@/' Tags: \- Key: pci-scope Value: "cde"

# **✅ Rotação automática de senha (Req. 8.3.9)**

SecretRotationSchedule: Type: AWS::SecretsManager::RotationSchedule Properties: SecretId: \!Ref DBPasswordSecret RotationLambdaARN: \!GetAtt PasswordRotationLambda.Arn RotationRules: AutomaticallyAfterDays: 90 \# Rotação trimestral

# **✅ Read Replica para relatórios (não acessa dados sensíveis diretamente)**

CDEDatabaseReadReplica: Type: AWS::RDS::DBInstance Properties: SourceDBInstanceIdentifier: \!Ref CDEDatabase DBInstanceClass: db.r5.large PubliclyAccessible: false StorageEncrypted: true \# Herda criptografia do master Tags: \- Key: pci-scope Value: "cde" \- Key: usage Value: "read-only-reporting"

\---

\#\#\#\# S3 Bucket para Logs com Criptografia  
\`\`\`yaml  
\# s3-logging-bucket.yaml \- Bucket para logs PCI

Resources:  
  PCILogsBucket:  
    Type: AWS::S3::Bucket  
    DeletionPolicy: Retain  \# ✅ NUNCA deletar logs acidentalmente  
    Properties:  
      BucketName: \!Sub 'pci-logs-${AWS::AccountId}-${AWS::Region}'  
        
      \# ✅ Criptografia server-side com KMS (Req. 3.5.1)  
      BucketEncryption:  
        ServerSideEncryptionConfiguration:  
          \- ServerSideEncryptionByDefault:  
              SSEAlgorithm: aws:kms  
              KMSMasterKeyID: \!GetAtt LogsKMSKey.Arn  
            BucketKeyEnabled: true  
        
      \# ✅ Versioning para proteção contra deleção (Req. 10.5.4)  
      VersioningConfiguration:  
        Status: Enabled  
        
      \# ✅ Lifecycle para mover para Glacier após 90 dias  
      LifecycleConfiguration:  
        Rules:  
          \- Id: MoveToGlacierAfter90Days  
            Status: Enabled  
            Transitions:  
              \- TransitionInDays: 90  
                StorageClass: GLACIER  
            \# ✅ Reter por 7 anos (comum em regulações financeiras)  
            ExpirationInDays: 2555  
            NoncurrentVersionExpirationInDays: 30  
        
      \# ✅ Block public access (Req. 1.2.1)  
      PublicAccessBlockConfiguration:  
        BlockPublicAcls: true  
        BlockPublicPolicy: true  
        IgnorePublicAcls: true  
        RestrictPublicBuckets: true  
        
      \# ✅ Logging do próprio bucket  
      LoggingConfiguration:  
        DestinationBucketName: \!Ref S3AccessLogsBucket  
        LogFilePrefix: pci-logs-bucket-access/  
        
      \# ✅ Notification para alertas de acesso suspeito  
      NotificationConfiguration:  
        LambdaConfigurations:  
          \- Event: s3:ObjectRemoved:\*  
            Function: \!GetAtt LogDeletionAlertLambda.Arn  
        
      Tags:  
        \- Key: pci-scope  
          Value: "cde"  
        \- Key: data-classification  
          Value: "audit-logs"

  \# ✅ Bucket Policy \- apenas CloudTrail e CloudWatch podem escrever  
  PCILogsBucketPolicy:  
    Type: AWS::S3::BucketPolicy  
    Properties:  
      Bucket: \!Ref PCILogsBucket  
      PolicyDocument:  
        Version: '2012-10-17'  
        Statement:  
          \# ✅ CloudTrail pode escrever  
          \- Sid: AWSCloudTrailAclCheck  
            Effect: Allow  
            Principal:  
              Service: cloudtrail.amazonaws.com  
            Action: 's3:GetBucketAcl'  
            Resource: \!GetAtt PCILogsBucket.Arn  
            
          \- Sid: AWSCloudTrailWrite  
            Effect: Allow  
            Principal:  
              Service: cloudtrail.amazonaws.com  
            Action: 's3:PutObject'  
            Resource: \!Sub '${PCILogsBucket.Arn}/cloudtrail/\*'  
            Condition:  
              StringEquals:  
                's3:x-amz-acl': 'bucket-owner-full-control'  
            
          \# ✅ CloudWatch Logs pode escrever  
          \- Sid: AWSLogDeliveryWrite  
            Effect: Allow  
            Principal:  
              Service: logs.amazonaws.com  
            Action: 's3:PutObject'  
            Resource: \!Sub '${PCILogsBucket.Arn}/cloudwatch/\*'  
            
          \# ✅ DENY deleção exceto por admin role específico  
          \- Sid: DenyDeletionExceptAdmin  
            Effect: Deny  
            Principal: '\*'  
            Action:  
              \- 's3:DeleteObject'  
              \- 's3:DeleteObjectVersion'  
            Resource: \!Sub '${PCILogsBucket.Arn}/\*'  
            Condition:  
              StringNotLike:  
                'aws:userId': \!Sub '${LogAdminRole}:\*'

  \# ✅ KMS Key para logs  
  LogsKMSKey:  
    Type: AWS::KMS::Key  
    Properties:  
      Description: "KMS key for PCI audit logs encryption"  
      KeyPolicy:  
        Version: '2012-10-17'  
        Statement:  
          \- Sid: Enable IAM User Permissions  
            Effect: Allow  
            Principal:  
              AWS: \!Sub 'arn:aws:iam::${AWS::AccountId}:root'  
            Action: 'kms:\*'  
            Resource: '\*'  
            
          \# ✅ CloudTrail e CloudWatch podem usar  
          \- Sid: Allow services to encrypt logs  
            Effect: Allow  
            Principal:  
              Service:  
                \- cloudtrail.amazonaws.com  
                \- logs.amazonaws.com  
            Action:  
              \- 'kms:Decrypt'  
              \- 'kms:GenerateDataKey'  
            Resource: '\*'  
            
          \# ✅ S3 pode descriptografar para replicação  
          \- Sid: Allow S3 to use the key  
            Effect: Allow  
            Principal:  
              Service: s3.amazonaws.com  
            Action:  
              \- 'kms:Decrypt'  
              \- 'kms:GenerateDataKey'  
            Resource: '\*'  
        
      EnableKeyRotation: true  
\`\`\`

\---

\#\#\# Requisito 8: IAM e MFA

\#\#\#\# IAM Policies com Princípio de Menor Privilégio  
\`\`\`json  
{  
  "Version": "2012-10-17",  
  "Statement": \[  
    {  
      "Sid": "DenyAllUnlessMFA",  
      "Effect": "Deny",  
      "NotAction": \[  
        "iam:CreateVirtualMFADevice",  
        "iam:EnableMFADevice",  
        "iam:GetUser",  
        "iam:ListMFADevices",  
        "iam:ListVirtualMFADevices",  
        "iam:ResyncMFADevice",  
        "sts:GetSessionToken"  
      \],  
      "Resource": "\*",  
      "Condition": {  
        "BoolIfExists": {  
          "aws:MultiFactorAuthPresent": "false"  
        }  
      }  
    },  
    {  
      "Sid": "AllowViewAccountInfo",  
      "Effect": "Allow",  
      "Action": \[  
        "iam:GetAccountPasswordPolicy",  
        "iam:GetAccountSummary",  
        "iam:ListVirtualMFADevices"  
      \],  
      "Resource": "\*"  
    },  
    {  
      "Sid": "AllowManageOwnPasswords",  
      "Effect": "Allow",  
      "Action": \[  
        "iam:ChangePassword",  
        "iam:GetUser"  
      \],  
      "Resource": "arn:aws:iam::\*:user/${aws:username}"  
    },  
    {  
      "Sid": "AllowManageOwnMFA",  
      "Effect": "Allow",  
      "Action": \[  
        "iam:CreateVirtualMFADevice",  
        "iam:DeleteVirtualMFADevice",  
        "iam:EnableMFADevice",  
        "iam:ResyncMFADevice"  
      \],  
      "Resource": \[  
        "arn:aws:iam::\*:mfa/${aws:username}",  
        "arn:aws:iam::\*:user/${aws:username}"  
      \]  
    }  
  \]  
}  
\`\`\`

\#\#\#\# Política de Senha IAM (Req. 8.3.6)  
\`\`\`yaml  
\# iam-password-policy.yaml

Resources:  
  IAMPasswordPolicy:  
    Type: Custom::IAMPasswordPolicy  
    Properties:  
      ServiceToken: \!GetAtt PasswordPolicyLambda.Arn  
      MinimumPasswordLength: 14  \# ✅ Req. 8.3.6: mínimo 12, usando 14  
      RequireSymbols: true  
      RequireNumbers: true  
      RequireUppercaseCharacters: true  
      RequireLowercaseCharacters: true  
      AllowUsersToChangePassword: true  
      ExpirePasswords: true  
      MaxPasswordAge: 90  \# ✅ Req. 8.3.9: trocar a cada 90 dias  
      PasswordReusePrevention: 4  \# ✅ Não reutilizar últimas 4 senhas  
      HardExpiry: false  \# Permitir grace period de 7 dias  
\`\`\`

\---

\#\#\# Requisito 10: CloudTrail e CloudWatch

\#\#\#\# CloudTrail para Audit Logging  
\`\`\`yaml  
\# cloudtrail.yaml \- Audit trail completo

Resources:  
  PCICloudTrail:  
    Type: AWS::CloudTrail::Trail  
    DependsOn: PCILogsBucketPolicy  
    Properties:  
      TrailName: pci-master-trail  
        
      \# ✅ S3 bucket com criptografia  
      S3BucketName: \!Ref PCILogsBucket  
      S3KeyPrefix: cloudtrail/  
        
      \# ✅ Habilitar para todas as regiões (Req. 10.2)  
      IsMultiRegionTrail: true  
        
      \# ✅ Incluir eventos globais (IAM, etc.)  
      IncludeGlobalServiceEvents: true  
        
      \# ✅ Log file validation para detectar adulteração (Req. 10.5.5)  
      EnableLogFileValidation: true  
        
      \# ✅ Criptografia com KMS  
      KMSKeyId: \!GetAtt LogsKMSKey.Arn  
        
      \# ✅ Eventos de management (API calls)  
      IsLogging: true  
        
      \# ✅ Eventos de data (S3 object-level, Lambda invocations)  
      EventSelectors:  
        \# Rastrear TODOS os eventos de management  
        \- ReadWriteType: All  
          IncludeManagementEvents: true  
          DataResources: \[\]  
          
        \# Rastrear acesso a buckets CDE  
        \- ReadWriteType: All  
          IncludeManagementEvents: false  
          DataResources:  
            \- Type: AWS::S3::Object  
              Values:  
                \- \!Sub '${CDEDataBucket.Arn}/\*'  
          
        \# Rastrear invocações de Lambdas CDE  
        \- ReadWriteType: All  
          IncludeManagementEvents: false  
          DataResources:  
            \- Type: AWS::Lambda::Function  
              Values:  
                \- \!GetAtt PaymentProcessingLambda.Arn  
        
      \# ✅ Insights para detectar atividades anômalas  
      InsightSelectors:  
        \- InsightType: ApiCallRateInsight  
        
      Tags:  
        \- Key: pci-scope  
          Value: "cde"  
        \- Key: compliance  
          Value: "pci-dss-req-10"

  \# ✅ CloudWatch Logs integration para análise em tempo real  
  CloudTrailLogGroup:  
    Type: AWS::Logs::LogGroup  
    Properties:  
      LogGroupName: /aws/cloudtrail/pci-master  
      RetentionInDays: 365  \# ✅ Req. 10.7: reter por 1 ano mínimo  
      KmsKeyId: \!GetAtt LogsKMSKey.Arn

  CloudTrailRole:  
    Type: AWS::IAM::Role  
    Properties:  
      AssumeRolePolicyDocument:  
        Version: '2012-10-17'  
        Statement:  
          \- Effect: Allow  
            Principal:  
              Service: cloudtrail.amazonaws.com  
            Action: 'sts:AssumeRole'  
      Policies:  
        \- PolicyName: CloudTrailLogsPolicy  
          PolicyDocument:  
            Version: '2012-10-17'  
            Statement:  
              \- Effect: Allow  
                Action:  
                  \- 'logs:CreateLogStream'  
                  \- 'logs:PutLogEvents'  
                Resource: \!GetAtt CloudTrailLogGroup.Arn

  \# ✅ Metric Filters para alertas (Req. 10.6)  
  RootAccountUsageMetricFilter:  
    Type: AWS::Logs::MetricFilter  
    Properties:  
      LogGroupName: \!Ref CloudTrailLogGroup  
      FilterPattern: '{ $.userIdentity.type \= "Root" && $.userIdentity.invokedBy NOT EXISTS && $.eventType \!= "AwsServiceEvent" }'  
      MetricTransformations:  
        \- MetricName: RootAccountUsage  
          MetricNamespace: PCI/Security  
          MetricValue: '1'

  RootAccountAlarm:  
    Type: AWS::CloudWatch::Alarm  
    Properties:  
      AlarmName: PCI-RootAccountUsage  
      AlarmDescription: "Alert when root account is used"  
      MetricName: RootAccountUsage  
      Namespace: PCI/Security  
      Statistic: Sum  
      Period: 60  
      EvaluationPeriods: 1  
      Threshold: 1  
      ComparisonOperator: GreaterThanOrEqualToThreshold  
      AlarmActions:  
        \- \!Ref SecurityAlertsTopic

  \# ✅ Alert para mudanças em Security Groups do CDE  
  SecurityGroupChangesFilter:  
    Type: AWS::Logs::MetricFilter  
    Properties:  
      LogGroupName: \!Ref CloudTrailLogGroup  
      FilterPattern: '{ ($.eventName \= AuthorizeSecurityGroupIngress) || ($.eventName \= AuthorizeSecurityGroupEgress) || ($.eventName \= RevokeSecurityGroupIngress) || ($.eventName \= RevokeSecurityGroupEgress) }'  
      MetricTransformations:  
        \- MetricName: SecurityGroupChanges  
          MetricNamespace: PCI/Network  
          MetricValue: '1'

  SecurityGroupChangesAlarm:  
    Type: AWS::CloudWatch::Alarm  
    Properties:  
      AlarmName: PCI-SecurityGroupChanges  
      MetricName: SecurityGroupChanges  
      Namespace: PCI/Network  
      Statistic: Sum  
      Period: 300  
      EvaluationPeriods: 1  
      Threshold: 1  
      ComparisonOperator: GreaterThanOrEqualToThreshold  
      AlarmActions:  
        \- \!Ref SecurityAlertsTopic  
\`\`\`

\---

\#\# 2.3 AWS Config para Compliance Contínuo  
\`\`\`yaml  
\# aws-config.yaml \- Monitora conformidade contínua

Resources:  
  ConfigRecorder:  
    Type: AWS::Config::ConfigurationRecorder  
    Properties:  
      Name: pci-config-recorder  
      RoleArn: \!GetAtt ConfigRole.Arn  
      RecordingGroup:  
        AllSupported: true  
        IncludeGlobalResourceTypes: true

  DeliveryChannel:  
    Type: AWS::Config::DeliveryChannel  
    Properties:  
      Name: pci-config-delivery  
      S3BucketName: \!Ref PCILogsBucket  
      SnsTopicARN: \!Ref ConfigChangesTop

ic  
      ConfigSnapshotDeliveryProperties:  
        DeliveryFrequency: TwentyFour\_Hours

  \# ✅ Regra: RDS deve ter criptografia habilitada  
  RDSEncryptionRule:  
    Type: AWS::Config::ConfigRule  
    DependsOn: ConfigRecorder  
    Properties:  
      ConfigRuleName: pci-rds-storage-encrypted  
      Description: "Verifica se RDS tem criptografia habilitada (Req. 3.5.1)"  
      Source:  
        Owner: AWS  
        SourceIdentifier: RDS\_STORAGE\_ENCRYPTED  
      Scope:  
        ComplianceResourceTypes:  
          \- AWS::RDS::DBInstance

  \# ✅ Regra: EC2 em CDE deve usar IMDSv2  
  EC2IMDSv2Rule:  
    Type: AWS::Config::ConfigRule  
    Properties:  
      ConfigRuleName: pci-ec2-imdsv2-required  
      Description: "EC2 deve usar IMDSv2 (Req. 2.2)"  
      Source:  
        Owner: AWS  
        SourceIdentifier: EC2\_IMDSV2\_CHECK  
      Scope:  
        ComplianceResourceTypes:  
          \- AWS::EC2::Instance

  \# ✅ Regra: S3 buckets devem ter criptografia  
  S3EncryptionRule:  
    Type: AWS::Config::ConfigRule  
    Properties:  
      ConfigRuleName: pci-s3-default-encryption  
      Source:  
        Owner: AWS  
        SourceIdentifier: S3\_DEFAULT\_ENCRYPTION\_KMS

  \# ✅ Regra: CloudTrail deve estar habilitado  
  CloudTrailEnabledRule:  
    Type: AWS::Config::ConfigRule  
    Properties:  
      ConfigRuleName: pci-cloudtrail-enabled  
      Source:  
        Owner: AWS  
        SourceIdentifier: CLOUD\_TRAIL\_ENABLED

  \# ✅ Regra: MFA deve estar habilitado para root  
  RootMFARule:  
    Type: AWS::Config::ConfigRule  
    Properties:  
      ConfigRuleName: pci-root-account-mfa-enabled  
      Source:  
        Owner: AWS  
        SourceIdentifier: ROOT\_ACCOUNT\_MFA\_ENABLED  
      MaximumExecutionFrequency: TwentyFour\_Hours

  \# ✅ Conformity Pack \- Bundle de regras PCI  
  PCIConformityPack:  
    Type: AWS::Config::ConformancePack  
    Properties:  
      ConformancePackName: pci-dss-conformance-pack  
      TemplateBody: |  
        Resources:  
          \# Pode incluir múltiplas regras em um pack  
\`\`\`

