# 

# 

# 

# 

**Guia de Implementação e Conformidade PCI-DSS v4.0**

Com Anexo Especializado em Ambientes Cloud  
---

# 

**[1\. Introdução Executiva	5](#1.-introdução-executiva)**

[1.1 O que é o PCI-DSS e Por Que Ele é Crítico para o Negócio	5](#1.1-o-que-é-o-pci-dss-e-por-que-ele-é-crítico-para-o-negócio)

[Além das Multas: O Verdadeiro Impacto nos Negócios	5](#além-das-multas:-o-verdadeiro-impacto-nos-negócios)

[O PCI-DSS Como Pilar de Governança	5](#o-pci-dss-como-pilar-de-governança)

[1.2 Quem Precisa Estar em Conformidade	5](#1.2-quem-precisa-estar-em-conformidade)

[Merchants (Comerciantes)	5](#merchants-\(comerciantes\))

[Service Providers (Provedores de Serviço)	6](#service-providers-\(provedores-de-serviço\))

[1.3 PCI-DSS v3.2.1 vs. v4.0 \- Evolução Estratégica	6](#1.3-pci-dss-v3.2.1-vs.-v4.0---evolução-estratégica)

[Principais Mudanças Filosóficas	6](#principais-mudanças-filosóficas)

[Novos Requisitos Críticos na v4.0	7](#novos-requisitos-críticos-na-v4.0)

[1\. Autenticação Multifator (MFA) Expandida	7](#1.-autenticação-multifator-\(mfa\)-expandida)

[2\. Proteção Contra E-Skimming (Magecart)	7](#2.-proteção-contra-e-skimming-\(magecart\))

[3\. Gerenciamento de Conta e Autenticação	7](#3.-gerenciamento-de-conta-e-autenticação)

[4\. Criptografia e Gerenciamento de Chaves	7](#4.-criptografia-e-gerenciamento-de-chaves)

[5\. Segmentação de Rede	7](#5.-segmentação-de-rede)

[6\. Controles de Acesso Baseados em Função	8](#6.-controles-de-acesso-baseados-em-função)

[Abordagem Personalizada (Customized Approach)	8](#abordagem-personalizada-\(customized-approach\))

[**2\. Níveis de Conformidade e Documentação	8**](#2.-níveis-de-conformidade-e-documentação)

[2.1 Matriz de Níveis de Validação	9](#2.1-matriz-de-níveis-de-validação)

[Para Merchants (Comerciantes)	9](#para-merchants-\(comerciantes\))

[Para Service Providers	9](#para-service-providers)

[2.2 Tipos de Documentação de Conformidade	10](#2.2-tipos-de-documentação-de-conformidade)

[Self-Assessment Questionnaire (SAQ)	10](#self-assessment-questionnaire-\(saq\))

[Report on Compliance (ROC)	10](#report-on-compliance-\(roc\))

[Attestation of Compliance (AOC)	11](#attestation-of-compliance-\(aoc\))

[2.3 Matriz de SAQs \- Qual Se Aplica ao Seu Cenário?	11](#2.3-matriz-de-saqs---qual-se-aplica-ao-seu-cenário?)

[Tabela Comparativa de SAQs	11](#tabela-comparativa-de-saqs)

[Descrições Detalhadas dos SAQs Mais Comuns	12](#descrições-detalhadas-dos-saqs-mais-comuns)

[SAQ A \- E-commerce com Redirect Total	12](#saq-a---e-commerce-com-redirect-total)

[SAQ A-EP \- E-commerce Parcialmente Terceirizado	13](#saq-a-ep---e-commerce-parcialmente-terceirizado)

[**3\. Mergulho Profundo nos 12 Requisitos	18**](#3.-mergulho-profundo-nos-12-requisitos)

[Estrutura dos 6 Objetivos	18](#estrutura-dos-6-objetivos)

[Requisito 1: Install and Maintain Network Security Controls	19](#requisito-1:-install-and-maintain-network-security-controls)

[Objetivo Principal	19](#objetivo-principal)

[O Que É Exigido (Explicação Técnica)	19](#o-que-é-exigido-\(explicação-técnica\))

[1.1 \- Processos e Configurações de Firewall	19](#1.1---processos-e-configurações-de-firewall)

[1.2 \- Network Segmentation	19](#1.2---network-segmentation)

[Exemplo Prático: Certo vs. Errado	20](#exemplo-prático:-certo-vs.-errado)

[❌ ERRADO \- Configuração Insegura	20](#❌-errado---configuração-insegura)

[✅ CORRETO \- Configuração Segura	20](#✅-correto---configuração-segura)

[Requisito 2: Apply Secure Configurations to All System Components	24](#requisito-2:-apply-secure-configurations-to-all-system-components)

[Objetivo Principal	24](#objetivo-principal-1)

[O Que É Exigido	24](#o-que-é-exigido)

[2.1 \- Processos de Hardening	24](#2.1---processos-de-hardening)

[Exemplo Prático: Certo vs. Errado	25](#exemplo-prático:-certo-vs.-errado-1)

[❌ ERRADO \- Servidor Web Padrão	25](#❌-errado---servidor-web-padrão)

[✅ CORRETO \- Servidor Web Hardened	25](#✅-correto---servidor-web-hardened)

[Exemplo Cloud: AWS EC2 Hardening	28](#exemplo-cloud:-aws-ec2-hardening)

[❌ ERRADO \- EC2 com AMI Padrão	28](#❌-errado---ec2-com-ami-padrão)

[✅ CORRETO \- EC2 Hardened com CIS	28](#✅-correto---ec2-hardened-com-cis)

[Requisito 3: Protect Stored Account Data	32](#requisito-3:-protect-stored-account-data)

[Objetivo Principal	32](#objetivo-principal-2)

[Regra de Ouro: NÃO ARMAZENE SE NÃO PRECISAR	32](#regra-de-ouro:-não-armazene-se-não-precisar)

[O Que É Exigido	32](#o-que-é-exigido-1)

[3.1 \- Política de Retenção	32](#3.1---política-de-retenção)

[3.4 \- Criptografia de PAN	32](#3.4---criptografia-de-pan)

[Exemplo Prático: Certo vs. Errado	33](#exemplo-prático:-certo-vs.-errado-2)

[❌ ERRADO \- Armazenamento Inseguro de Cartões	33](#❌-errado---armazenamento-inseguro-de-cartões)

[✅ CORRETO \- Tokenização com Gateway de Pagamento	34](#✅-correto---tokenização-com-gateway-de-pagamento)

[✅ ALTERNATIVA \- Se PRECISAR Armazenar (Billing Recorrente)	38](#✅-alternativa---se-precisar-armazenar-\(billing-recorrente\))

[Comparação: Tokenização vs. Criptografia	43](#comparação:-tokenização-vs.-criptografia)

[Requisito 4: Protect Cardholder Data with Strong Cryptography During Transmission Over Open, Public Networks	44](#requisito-4:-protect-cardholder-data-with-strong-cryptography-during-transmission-over-open,-public-networks)

[Objetivo Principal	44](#objetivo-principal-3)

[O Que É Exigido	44](#o-que-é-exigido-2)

[4.2 \- Criptografia em Trânsito	44](#4.2---criptografia-em-trânsito)

[Exemplo Prático: Certo vs. Errado	45](#exemplo-prático:-certo-vs.-errado-3)

[❌ ERRADO \- Configuração TLS Fraca	45](#❌-errado---configuração-tls-fraca)

[✅ CORRETO \- Configuração TLS Moderna e Segura	46](#✅-correto---configuração-tls-moderna-e-segura)

[Impacto Cloud: AWS Application Load Balancer	48](#impacto-cloud:-aws-application-load-balancer)

[Requisito 5-6: Protect All Systems and Networks from Malicious Software and Develop and Maintain Secure Systems and Software	50](#requisito-5-6:-protect-all-systems-and-networks-from-malicious-software-and-develop-and-maintain-secure-systems-and-software)

[Requisito 5: Antimalware	50](#requisito-5:-antimalware)

[Requisito 6: Código Seguro e Gestão de Vulnerabilidades	50](#requisito-6:-código-seguro-e-gestão-de-vulnerabilidades)

[6.2 \- Identificar e Corrigir Vulnerabilidades	51](#6.2---identificar-e-corrigir-vulnerabilidades)

[6.4 \- Desenvolver Código Seguro	51](#6.4---desenvolver-código-seguro)

[Requisito 7-9: Restrict Access to System Components and Cardholder Data by Business Need to Know	54](#requisito-7-9:-restrict-access-to-system-components-and-cardholder-data-by-business-need-to-know)

[Requisito 7: Controle de Acesso Baseado em Função (RBAC)	54](#requisito-7:-controle-de-acesso-baseado-em-função-\(rbac\))

[Requisito 8: Identificar Usuários e Autenticar Acesso	54](#requisito-8:-identificar-usuários-e-autenticar-acesso)

[8.3 \- Senhas Fortes	54](#8.3---senhas-fortes)

[8.4 \- MFA Expandido	54](#8.4---mfa-expandido)

[Requisito 9: Restringir Acesso Físico a Dados de Cartão	56](#requisito-9:-restringir-acesso-físico-a-dados-de-cartão)

[Requisito 10-11: Log All Access and Regularly Monitor and Test Networks	57](#requisito-10-11:-log-all-access-and-regularly-monitor-and-test-networks)

[Requisito 10: Log e Monitorar Todos os Acessos	57](#requisito-10:-log-e-monitorar-todos-os-acessos)

[Requisito 11: Testes de Segurança Regulares	59](#requisito-11:-testes-de-segurança-regulares)

[11.3 \- Testes de Penetração	59](#11.3---testes-de-penetração)

[11.4 \- Detecção de Intrusão/Prevenção	59](#11.4---detecção-de-intrusão/prevenção)

[11.5 \- Monitoramento de Integridade de Arquivos (FIM)	59](#11.5---monitoramento-de-integridade-de-arquivos-\(fim\))

[Passo 2.2: Priorizar Gaps	68](#passo-2.2:-priorizar-gaps)

[Fase 3: Remediação (Mês 3-6)	69](#fase-3:-remediação-\(mês-3-6\))

[Passo 3.1: Quick Wins (Primeiras 2 Semanas)	69](#passo-3.1:-quick-wins-\(primeiras-2-semanas\))

[Passo 3.2: Implementações de Médio Prazo (Mês 1-3)	69](#passo-3.2:-implementações-de-médio-prazo-\(mês-1-3\))

[Passo 3.3: Projetos de Longo Prazo (Mês 3-6)	70](#passo-3.3:-projetos-de-longo-prazo-\(mês-3-6\))

[Fase 4: Validação e Certificação (Mês 6-7)	70](#fase-4:-validação-e-certificação-\(mês-6-7\))

[Passo 4.1: Pre-Audit Readiness Check	70](#passo-4.1:-pre-audit-readiness-check)

[Passo 4.2: Scans de Vulnerabilidade (ASV)	70](#passo-4.2:-scans-de-vulnerabilidade-\(asv\))

[Passo 4.3: Auditoria (ROC) ou Completar SAQ	70](#passo-4.3:-auditoria-\(roc\)-ou-completar-saq)

[Passo 4.4: Submissão de AOC	71](#passo-4.4:-submissão-de-aoc)

[Fase 5: Manutenção Contínua (Contínuo)	71](#fase-5:-manutenção-contínua-\(contínuo\))

[Tarefas Trimestrais:	71](#tarefas-trimestrais:)

[Tarefas Anuais:	71](#tarefas-anuais:)

[Contínuo:	71](#contínuo:)

[**6\. Boas Práticas e Erros Comuns	72**](#6.-boas-práticas-e-erros-comuns)

[Os 5 Maiores Erros que Causam Falhas na Auditoria	72](#os-5-maiores-erros-que-causam-falhas-na-auditoria)

[Erro \#1: Armazenar Dados Proibidos	72](#erro-#1:-armazenar-dados-proibidos)

[Erro \#3: Falta de Evidências	74](#erro-#3:-falta-de-evidências)

[Erro \#4: Subestimar Requisitos de Service Providers	74](#erro-#4:-subestimar-requisitos-de-service-providers)

[Erro \#5: MFA Inadequado ou Mal Implementado	74](#erro-#5:-mfa-inadequado-ou-mal-implementado)

[Boas Práticas: Tokenização e P2PE	75](#boas-práticas:-tokenização-e-p2pe)

[Tokenização	75](#tokenização)

[Recursos Adicionais	80](#recursos-adicionais)

[Documentação Oficial:	80](#documentação-oficial:)

[Ferramentas:	80](#ferramentas:)

[Treinamento:	80](#treinamento:)

[Mensagem Final	80](#mensagem-final)

# **1\. Introdução Executiva** {#1.-introdução-executiva}

## **1.1 O que é o PCI-DSS e Por Que Ele é Crítico para o Negócio** {#1.1-o-que-é-o-pci-dss-e-por-que-ele-é-crítico-para-o-negócio}

O **Payment Card Industry Data Security Standard (PCI-DSS)** é um conjunto de padrões de segurança da informação estabelecido pelo PCI Security Standards Council (PCI SSC), fundado pelas principais bandeiras de cartões de crédito: Visa, Mastercard, American Express, Discover e JCB.

### **Além das Multas: O Verdadeiro Impacto nos Negócios** {#além-das-multas:-o-verdadeiro-impacto-nos-negócios}

Embora as penalidades financeiras sejam significativas (variando de $5.000 a $100.000 por mês, dependendo do nível e da bandeira), os verdadeiros riscos de não conformidade vão muito além:

* **Perda de Credenciamento**: As bandeiras podem revogar sua capacidade de processar transações com cartão, essencialmente encerrando operações de e-commerce ou varejo.  
* **Danos Reputacionais**: Violações de dados podem destruir a confiança do cliente. Estudos mostram que 65% dos consumidores não voltam a fazer negócios com empresas que sofreram vazamento de dados.  
* **Custos de Remediação**: O custo médio de uma violação de dados em 2024 é superior a $4,45 milhões globalmente, incluindo investigação forense, notificação de clientes, monitoramento de crédito e litígios.  
* **Aumento nas Taxas de Processamento**: Mesmo sem violação, a não conformidade pode resultar em taxas de processamento mais altas impostas pelos adquirentes.  
* **Impacto em M\&A**: Due diligence de conformidade é crítica em fusões e aquisições. Não conformidade pode desvalorizar ou inviabilizar negociações.

### **O PCI-DSS Como Pilar de Governança** {#o-pci-dss-como-pilar-de-governança}

O PCI-DSS não deve ser visto como um "checkbox de compliance", mas sim como a base de um programa robusto de segurança que:

* Protege a marca e a reputação corporativa  
* Demonstra diligência devida perante stakeholders e investidores  
* Alinha-se com frameworks de governança (ISO 27001, NIST, SOC 2\)  
* Reduz superfície de ataque e risco cibernético geral

---

## **1.2 Quem Precisa Estar em Conformidade** {#1.2-quem-precisa-estar-em-conformidade}

### **Merchants (Comerciantes)** {#merchants-(comerciantes)}

Qualquer organização que **aceita, transmite ou armazena** dados de cartão de pagamento, independentemente do canal:

* **E-commerce**: Lojas virtuais, marketplaces, SaaS com billing  
* **Varejo Físico**: Lojas com POS (Point of Sale)  
* **MOTO (Mail Order/Telephone Order)**: Call centers, vendas por telefone  
* **Omnichannel**: Operações híbridas com múltiplos pontos de contato

**Importante**: Mesmo se você usa um gateway de pagamento terceirizado, ainda pode ter obrigações de conformidade dependendo de como os dados fluem pela sua infraestrutura.

### **Service Providers (Provedores de Serviço)** {#service-providers-(provedores-de-serviço)}

Entidades que **armazenam, processam ou transmitem** dados de cartão em nome de outras organizações:

* **Gateways de Pagamento**: Adyen, Stripe, PayPal  
* **Adquirentes/Processadores**: Stone, Cielo, Rede  
* **Hosting Providers**: Empresas que hospedam ambientes CDE (Cardholder Data Environment)  
* **Provedores de Tokenização/P2PE**  
* **Desenvolvedores de Software** que criam aplicações que lidam com dados de cartão  
* **MSPs (Managed Service Providers)** com acesso a ambientes CDE

**Diferença Crítica**: Service Providers geralmente enfrentam requisitos mais rigorosos, incluindo auditorias anuais obrigatórias mesmo em volumes menores, e validações de segmentação de rede mais complexas quando atendem múltiplos clientes.

---

## **1.3 PCI-DSS v3.2.1 vs. v4.0 \- Evolução Estratégica** {#1.3-pci-dss-v3.2.1-vs.-v4.0---evolução-estratégica}

A versão 4.0, publicada em março de 2022 com vigência obrigatória desde 31 de março de 2024, representa a maior atualização em uma década. O período de transição se estende até 31 de março de 2025 para requisitos específicos.

### **Principais Mudanças Filosóficas** {#principais-mudanças-filosóficas}

| Aspecto | v3.2.1 | v4.0 |
| ----- | ----- | ----- |
| **Abordagem** | Prescritiva ("faça exatamente isso") | Flexível (Defined \+ Customized Approach) |
| **Foco** | Compliance checkbox | Segurança contínua e efetiva |
| **Documentação** | Baseada em evidências estáticas | Validação de controles personalizados |
| **Atualização** | Reativa a ameaças | Proativa com best practices evolutivas |

### **Novos Requisitos Críticos na v4.0** {#novos-requisitos-críticos-na-v4.0}

#### **1\. Autenticação Multifator (MFA) Expandida** {#1.-autenticação-multifator-(mfa)-expandida}

* **v3.2.1**: MFA obrigatório apenas para acesso remoto ao CDE  
* **v4.0**: MFA para **TODO** acesso ao CDE e sistemas com dados de cartão, incluindo acesso local/console (Requisito 8.4.2)  
* **Impacto**: Necessidade de implementar MFA em jumpboxes, bastion hosts, acesso a bancos de dados, consoles administrativos

#### **2\. Proteção Contra E-Skimming (Magecart)** {#2.-proteção-contra-e-skimming-(magecart)}

* **Novo Requisito 6.4.3**: Implementar controles para detectar e prevenir scripts maliciosos em páginas de pagamento  
* **Novo Requisito 11.6.1**: Detectar mudanças não autorizadas em páginas de pagamento  
* **Técnicas Exigidas**:  
  * Content Security Policy (CSP)  
  * Subresource Integrity (SRI)  
  * Change detection mechanisms  
  * JavaScript integrity monitoring

#### **3\. Gerenciamento de Conta e Autenticação** {#3.-gerenciamento-de-conta-e-autenticação}

* **Requisito 8.3.6**: Senhas com no mínimo 12 caracteres (anteriormente 7\)  
* **Requisito 8.3.10**: Implementar rate limiting para tentativas de autenticação  
* **Requisito 8.6.3**: Inventário e gerenciamento de contas de aplicação e sistema

#### **4\. Criptografia e Gerenciamento de Chaves** {#4.-criptografia-e-gerenciamento-de-chaves}

* **Requisito 4.2.1**: Agora exige algoritmos fortes e proíbe explicitamente SSL, TLS 1.0 e TLS 1.1  
* **Requisito 12.3.3**: Revisão de chaves criptográficas pelo menos anualmente  
* **Requisito 3.5.1**: Procedimentos para gerenciamento de chaves ao longo do ciclo de vida

#### **5\. Segmentação de Rede** {#5.-segmentação-de-rede}

* **Requisito 11.4.6**: Se você afirma ter segmentação, agora precisa validá-la através de testes de penetração focados  
* Segmentação não é mais "opcional de fato" \- se você a usa para reduzir escopo, precisa provar sua eficácia

#### **6\. Controles de Acesso Baseados em Função** {#6.-controles-de-acesso-baseados-em-função}

* **Requisito 7.2.5**: Documentação de privilégios de acesso incluindo justificativa de negócio  
* **Requisito 7.2.6**: Revisão de privilégios pelo menos a cada 6 meses

### **Abordagem Personalizada (Customized Approach)** {#abordagem-personalizada-(customized-approach)}

**Conceito Revolucionário**: Pela primeira vez, o PCI-DSS permite que organizações implementem controles personalizados desde que demonstrem que atingem os **objetivos de controle** de cada requisito.

**Defined Approach** (Tradicional):

* Siga as instruções específicas do padrão  
* Implementação prescritiva  
* Mais fácil de auditar, mas menos flexível

**Customized Approach** (Nova):

* Defina seus próprios controles  
* Demonstre através de **Targeted Risk Analysis** que atingiu o objetivo  
* Documente como seus controles mitigam os riscos  
* Requer aprovação do QSA durante auditoria

**Exemplo Prático**:

* **Requisito**: Alterar senhas padrão (Req. 2.2.2)  
* **Defined**: Trocar todas as senhas padrão antes da implantação  
* **Customized**: Implementar certificados mútuo (mTLS) que elimina o uso de senhas, eliminando o risco associado a senhas padrão

**Quando Usar Customized Approach**:

* Ambientes cloud-native com controles imaturos no Defined Approach  
* Infraestruturas complexas onde controles tradicionais não se aplicam  
* Inovações tecnológicas (containers, serverless, blockchain)

**Cuidado**: A maioria das organizações ainda usará Defined Approach. Customized requer maturidade significativa de segurança e documentação rigorosa.

---

# **2\. Níveis de Conformidade e Documentação** {#2.-níveis-de-conformidade-e-documentação}

## **2.1 Matriz de Níveis de Validação** {#2.1-matriz-de-níveis-de-validação}

O nível de validação determina a rigorosidade da certificação e é baseado no **volume anual de transações**.

### **Para Merchants (Comerciantes)** {#para-merchants-(comerciantes)}

| Nível | Volume Anual de Transações | Requisitos de Validação |
| ----- | ----- | ----- |
| **Level 1** | \> 6 milhões de transações em qualquer bandeira OU qualquer merchant com violação de dados | • Auditoria anual on-site por QSA • Report on Compliance (ROC) • Attestation of Compliance (AOC) • Scan trimestral de vulnerabilidades por ASV |
| **Level 2** | 1 milhão a 6 milhões de transações | • SAQ anual • AOC assinado por executivo • Scan trimestral por ASV • Algumas adquirentes podem exigir ROC |
| **Level 3** | 20.000 a 1 milhão de transações e-commerce | • SAQ anual • AOC assinado por executivo • Scan trimestral por ASV |
| **Level 4** | \< 20.000 transações e-commerce OU \< 1 milhão de transações totais | • SAQ anual (às vezes opcional) • AOC (quando exigido pela adquirente) • Scan trimestral por ASV (quando aplicável) |

### **Para Service Providers** {#para-service-providers}

| Nível | Volume Anual de Transações | Requisitos de Validação |
| ----- | ----- | ----- |
| **Level 1** | \> 300.000 transações processadas | • Auditoria anual on-site por QSA • ROC completo • AOC • Scan trimestral por ASV • Attestation of Compliance para cada bandeira |
| **Level 2** | \< 300.000 transações processadas | • SAQ anual OU ROC (a critério da adquirente/bandeira) • AOC • Scan trimestral por ASV |

**Observação Crítica**: As bandeiras individuais (Visa, Mastercard, etc.) podem ter critérios ligeiramente diferentes. Sempre consulte os programas de compliance de cada bandeira:

* Visa: Visa Account Information Security (AIS)  
* Mastercard: Site Data Protection (SDP)

---

## **2.2 Tipos de Documentação de Conformidade** {#2.2-tipos-de-documentação-de-conformidade}

### **Self-Assessment Questionnaire (SAQ)** {#self-assessment-questionnaire-(saq)}

Questionário de autoavaliação que permite que merchants validem sua própria conformidade sem auditoria externa completa.

**Estrutura**:

* Série de perguntas Sim/Não baseadas nos 12 requisitos  
* Exige descrição de implementação para cada "Sim"  
* "Não" requer plano de remediação com data-alvo  
* Assinatura de executivo atestando conformidade

### **Report on Compliance (ROC)** {#report-on-compliance-(roc)}

Relatório formal de auditoria produzido por QSA certificado.

**Conteúdo**:

* Narrativa detalhada do ambiente auditado  
* Descrição de escopo (network diagrams, fluxos de dados)  
* Avaliação de cada um dos \~400 sub-requisitos  
* Evidências testadas (screenshots, configurações, políticas)  
* Observações e compensating controls  
* Conclusão de conformidade ou não-conformidade

**Duração**: Tipicamente 40-120 horas de trabalho do QSA, dependendo da complexidade.

### **Attestation of Compliance (AOC)** {#attestation-of-compliance-(aoc)}

Documento executivo de 2-4 páginas que atesta formalmente a conformidade.

**Componentes**:

* Identificação da entidade auditada  
* Tipo de validação (SAQ tipo X, ROC)  
* Período de validade (12 meses)  
* Assinatura de executivo (merchant) ou QSA (para ROC)  
* Data da validação  
* Escopo de aplicabilidade (quais canais, localizações)

**Importância**: É o documento que você entrega para sua adquirente, bandeiras de cartão, e parceiros comerciais como prova de conformidade.

---

## **2.3 Matriz de SAQs \- Qual Se Aplica ao Seu Cenário?** {#2.3-matriz-de-saqs---qual-se-aplica-ao-seu-cenário?}

Existem 9 tipos de SAQ, cada um desenhado para um modelo de negócio específico. Escolher o SAQ correto é **crítico** \- usar o errado pode resultar em não-conformidade mesmo com todos os controles implementados.

### **Tabela Comparativa de SAQs** {#tabela-comparativa-de-saqs}

| Tipo SAQ | Cenário de Negócio | Nº de Requisitos | Complexidade | Escopo CDE |
| ----- | ----- | ----- | ----- | ----- |
| **A** | E-commerce com redirect completo (sem dados no servidor) | 22 | ★☆☆☆☆ | Nenhum |
| **A-EP** | E-commerce parcialmente terceirizado (dados trafegam pelo servidor mas não armazenam) | 169 | ★★★☆☆ | Limitado |
| **B** | POS standalone com linha telefônica (imprint machines) | 41 | ★☆☆☆☆ | Físico apenas |
| **B-IP** | POS com conexão IP (não conectado a outros sistemas) | 82 | ★★☆☆☆ | Terminal isolado |
| **C-VT** | Virtual Terminal (digitação manual em portal web) | 160 | ★★★☆☆ | Estação de trabalho |
| **C** | Sistemas de pagamento integrados (POS em rede) | 160 | ★★★☆☆ | Rede interna |
| **D-Merchant** | Todos os outros cenários (e-commerce próprio, call center, armazenamento) | 329 | ★★★★★ | Completo |
| **D-Service Provider** | Service providers que não se encaixam em outros SAQs | 329 | ★★★★★ | Completo |
| **P2PE-HW** | Hardware P2PE validado pelo PCI Council | 32 | ★☆☆☆☆ | Apenas físico |

### **Descrições Detalhadas dos SAQs Mais Comuns** {#descrições-detalhadas-dos-saqs-mais-comuns}

#### **SAQ A \- E-commerce com Redirect Total** {#saq-a---e-commerce-com-redirect-total}

**Quando Usar**:

* Checkout totalmente hospedado por terceiros (ex: Stripe Checkout, PayPal)  
* Seu servidor **NUNCA** vê, processa, armazena ou transmite dados de cartão  
* Cliente é redirecionado para página do provedor de pagamento  
* Dados de cartão NÃO passam pelos seus servidores ou navegadores

**Exemplo Correto**:

\[Seu Site\] → Botão "Pagar" → \[Redirect para Stripe Hosted Checkout\]

                                ↓

                          \[Cliente insere dados\]

                                ↓

                      \[Stripe processa pagamento\]

                                ↓

                    \[Redirect de volta com token\]

                                ↓

                     \[Você completa o pedido\]

**Controles Principais**:

* Política de segurança da informação  
* Controle de acessos a sistemas  
* Scans de vulnerabilidade trimestrais (se tem website público)  
* Proteção contra e-skimming (Req. 11.6.1 v4.0)

**Erro Comum**: Empresas que usam iframes embarcados acham que se qualificam para SAQ A. **Não se qualificam** \- precisam de SAQ A-EP.

---

#### **SAQ A-EP \- E-commerce Parcialmente Terceirizado** {#saq-a-ep---e-commerce-parcialmente-terceirizado}

**Quando Usar**:

* Checkout em iframe embarcado no seu site  
* Usa JavaScript de terceiro (Stripe Elements, Adyen Web Drop-in)  
* Dados de cartão passam PELO navegador do cliente no seu domínio  
* Seu servidor NÃO processa ou armazena dados de cartão

**Exemplo Correto**:

html

*\<\!-- Seu site carrega JavaScript do provedor \--\>*

\<script src\="https://js.stripe.com/v3/"\>\</script\>

*\<\!-- Cliente digita dados em campo controlado por terceiro \--\>*

\<div id\="card-element"\>\</div\>

*\<\!-- Dados vão direto do navegador para o provedor \--\>*

*\<\!-- Você recebe apenas um token \--\>*

\`\`\`

\*\*Diferença Crítica vs. SAQ A\*\*:

\- Dados de cartão aparecem em páginas sob seu controle (seu domínio)

\- Você é responsável por proteger contra e-skimming/Magecart

\- Precisa de Content Security Policy (CSP) robusto

\- Deve monitorar mudanças em scripts de pagamento

\*\*Controles Adicionais vs. SAQ A\*\*:

\- Segmentação de rede (se tiver outros sistemas)

\- Hardening de servidores web

\- WAF (Web Application Firewall)

\- File Integrity Monitoring (FIM) nas páginas de checkout

\- Gerenciamento de patches do webserver

\- Controles de e-skimming (Req. 6.4.3, 11.6.1)

\*\*Complexidade\*\*: Requer 169 requisitos vs. 22 do SAQ A.

\---

\#\#\#\# SAQ D \- Merchant (Todos os Outros Cenários)

\*\*Quando Usar\*\*:

\- Desenvolveu sua própria integração de pagamento

\- Armazena, processa ou transmite dados de cartão em seus sistemas

\- Call center onde agentes digitam dados de cartão

\- Qualquer cenário que não se encaixa nos SAQs específicos

\*\*Cenários Comuns\*\*:

1\. \*\*E-commerce Proprietário\*\*: API de pagamento integrada diretamente ao backend

2\. \*\*Call Center/MOTO\*\*: Agentes recebem dados de cartão por telefone

3\. \*\*Armazenamento de Cartões\*\*: Billing recorrente com dados armazenados

4\. \*\*POS Integrado\*\*: Terminais conectados ao sistema de gestão (ERP)

\*\*Complexidade\*\*: É essencialmente uma auditoria completa em formato de autoavaliação:

\- 329 requisitos para validar

\- Todos os 12 objetivos de controle

\- Pode levar 3-6 meses para primeira certificação

\*\*Quando SAQ D Vira ROC\*\*:

\- Muitas adquirentes exigem ROC (auditoria externa) mesmo para Level 2 se for SAQ D

\- Recomendação: Se você está em SAQ D Level 2, planeje para ROC

\*\*Estratégia de Redução de Escopo\*\*: Se você está em SAQ D, \*\*PRIORIZE\*\* reduzir para outro SAQ:

\- Migre para gateway terceirizado → SAQ A

\- Implemente tokenização → SAQ A-EP

\- Implemente P2PE validado → SAQ P2PE-HW

\---

\#\#\#\# SAQ P2PE-HW \- Point-to-Point Encryption

\*\*Quando Usar\*\*:

\- Usa solução P2PE validada pelo PCI Council (não qualquer criptografia\!)

\- Hardware especificamente certificado (lista no PCI SSC website)

\- Dados são criptografados no terminal e descriptografados apenas pelo provedor

\- Você NUNCA tem acesso a dados de cartão em claro

\*\*Benefícios\*\*:

\- Apenas 32 requisitos (vs. 329 do SAQ D)

\- Remove sua infraestrutura de rede do escopo CDE

\- Foco em segurança física dos terminais

\*\*Requisitos Críticos\*\*:

\- Usar APENAS soluções P2PE listadas no PCI Council

\- Não modificar os terminais ou quebrar encryption envelope

\- Gerenciar inventário de dispositivos

\- Treinar funcionários sobre manuseio de terminais

\*\*Erro Fatal\*\*: Usar criptografia "genérica" (E2EE) e achar que é P2PE. \*\*P2PE é um padrão específico validado pelo PCI Council\*\*.

\---

\#\#\# Como Identificar Seu SAQ \- Fluxograma de Decisão

\`\`\`

┌─────────────────────────────────────────────────────┐

│ Você processa transações com cartão?                │

└─────────────────┬───────────────────────────────────┘

                  │

                  ├─ NÃO → Não precisa de PCI

                  │

                  └─ SIM

                      │

┌─────────────────────┴───────────────────────────────┐

│ Como os dados de cartão são processados?            │

└─────────────────┬───────────────────────────────────┘

                  │

        ┌─────────┴─────────┬──────────┬──────────────┐

        │                   │          │              │

    E-commerce          POS Físico  Call Center    Outro

        │                   │          │              │

        ▼                   ▼          ▼              ▼

┌───────────────┐   ┌──────────┐  ┌────────┐   ┌─────────┐

│ Redirect 100%?│   │ P2PE     │  │ Virtual│   │         │

│               │   │ Validado?│  │Terminal│   │  SAQ D  │

└───┬───────────┘   └────┬─────┘  │ Web?   │   │         │

    │                    │         └───┬────┘   └─────────┘

    ├─ SIM → SAQ A      ├─ SIM → P2PE │

    │                    │             ├─ SIM → SAQ C-VT

    └─ NÃO               └─ NÃO        │

         │                    │        └─ NÃO → SAQ D

         ▼                    ▼

   ┌──────────┐        ┌──────────┐

   │ iFrame/  │        │ Terminal │

   │ JS 3rd?  │        │ IP sem   │

   │          │        │ conexão? │

   └────┬─────┘        └────┬─────┘

        │                   │

        ├─ SIM → SAQ A-EP   ├─ SIM → SAQ B-IP

        │                   │

        └─ NÃO → SAQ D      └─ NÃO → SAQ C ou D

---

# **3\. Mergulho Profundo nos 12 Requisitos** {#3.-mergulho-profundo-nos-12-requisitos}

O PCI-DSS é estruturado em **6 Objetivos de Controle** que abrangem **12 Requisitos principais**, expandidos em aproximadamente **400 sub-requisitos** na versão 4.0.

## **Estrutura dos 6 Objetivos** {#estrutura-dos-6-objetivos}

| Objetivo | Requisitos | Foco |
| ----- | ----- | ----- |
| **1\. Build and Maintain a Secure Network and Systems** | Req. 1-2 | Firewall, configurações seguras |
| **2\. Protect Account Data** | Req. 3-4 | Criptografia, transmissão segura |
| **3\. Maintain a Vulnerability Management Program** | Req. 5-6 | Antimalware, código seguro |
| **4\. Implement Strong Access Control Measures** | Req. 7-9 | Controle de acesso, autenticação |
| **5\. Regularly Monitor and Test Networks** | Req. 10-11 | Logs, testes de segurança |
| **6\. Maintain an Information Security Policy** | Req. 12 | Governança, políticas |

---

## **Requisito 1: Install and Maintain Network Security Controls** {#requisito-1:-install-and-maintain-network-security-controls}

### **Objetivo Principal** {#objetivo-principal}

Proteger dados de cartão através de controles de rede que restringem tráfego entre redes não confiáveis (internet) e o CDE (Cardholder Data Environment).

### **O Que É Exigido (Explicação Técnica)** {#o-que-é-exigido-(explicação-técnica)}

#### **1.1 \- Processos e Configurações de Firewall** {#1.1---processos-e-configurações-de-firewall}

**Sub-requisitos chave**:

* **1.2.1**: Documentar e justificar todos os serviços, protocolos e portas permitidos  
* **1.2.2**: Revisar configurações de firewall pelo menos semestralmente  
* **1.2.3**: Implementar regra de "deny all" ao final de cada ruleset  
* **1.2.4**: Permitir apenas tráfego necessário ao CDE

**Mudanças na v4.0**:

* **1.3.1**: Implementar controles de segmentação de rede para separar CDE de outras redes  
* **1.4.2**: Se usar cloud ou virtualização, documentar como segmentação é mantida

#### **1.2 \- Network Segmentation** {#1.2---network-segmentation}

A segmentação NÃO é obrigatória, mas se você a usa para **reduzir escopo**, deve provar sua eficácia.

**v4.0 Novo**: **Requisito 11.4.6** \- Testes de penetração devem validar que segmentação previne acesso não autorizado.

---

### **Exemplo Prático: Certo vs. Errado** {#exemplo-prático:-certo-vs.-errado}

#### **❌ ERRADO \- Configuração Insegura** {#❌-errado---configuração-insegura}

bash

*\# Firewall ruleset sem padrão deny*

iptables \-A INPUT \-p tcp \--dport 443 \-j ACCEPT

iptables \-A INPUT \-p tcp \--dport 80 \-j ACCEPT

iptables \-A INPUT \-p tcp \--dport 22 \-j ACCEPT

*\# PROBLEMA: Sem regra deny-all, outras portas ficam abertas por padrão*

**Problemas**:

1. Sem regra de bloqueio padrão  
2. SSH (22) aberto para qualquer origem  
3. Sem justificativa documentada de cada regra  
4. Sem revisão periódica

---

#### **✅ CORRETO \- Configuração Segura** {#✅-correto---configuração-segura}

bash

*\# Firewall ruleset com princípio de menor privilégio*

*\# 1\. DROP tudo por padrão*

iptables \-P INPUT DROP

iptables \-P FORWARD DROP

iptables \-P OUTPUT DROP

*\# 2\. Permitir tráfego estabelecido*

iptables \-A INPUT \-m state \--state ESTABLISHED,RELATED \-j ACCEPT

*\# 3\. HTTPS apenas de IPs específicos (WAF/CDN)*

iptables \-A INPUT \-p tcp \-s 203.0.113.0/24 \--dport 443 \-j ACCEPT

*\# 4\. SSH apenas de bastion host com MFA*

iptables \-A INPUT \-p tcp \-s 198.51.100.10 \--dport 22 \-j ACCEPT

*\# 5\. Regra de log antes de drop final*

iptables \-A INPUT \-j LOG \--log-prefix "FIREWALL-DROP: "

iptables \-A INPUT \-j DROP

\`\`\`

\*\*Documentação associada\*\*:

\`\`\`

Regra *\#3: HTTPS (443) de CDN Cloudflare*

Justificativa: Tráfego web de clientes passa por WAF antes de CDE

Aprovado por: CISO João Silva em 15/01/2025

Próxima revisão: 15/07/2025

Regra *\#4: SSH (22) de Bastion 198.51.100.10*

Justificativa: Acesso administrativo apenas via jumpbox com MFA

Aprovado por: CISO João Silva em 15/01/2025

Próxima revisão: 15/07/2025

\`\`\`

\---

*\#\#\# Impacto da Nuvem (Modelo de Responsabilidade Compartilhada)*

*\#\#\#\# AWS*

\*\*Responsabilidade AWS\*\*:

\- Segurança FÍSICA da rede (hardware, data centers)

\- Isolamento entre clientes (hypervisor)

\*\*SUA Responsabilidade\*\*:

\- \*\*Security Groups\*\*: Firewall stateful para instâncias EC2

\- \*\*NACLs (Network ACLs)\*\*: Firewall stateless para subnets

\- \*\*VPC\*\*: Segmentação de redes virtuais

\- \*\*WAF\*\*: Proteção de aplicações web

\- \*\*Transit Gateway\*\*: Controle de tráfego entre VPCs

\*\*Exemplo de Segmentação AWS Compliant\*\*:

\`\`\`

VPC 10.0.0.0/16

│

├── Public Subnet (10.0.1.0/24)

│   ├── NAT Gateway

│   └── Application Load Balancer (WAF enabled)

│

├── Private Subnet \- DMZ (10.0.2.0/24)

│   ├── Web Servers (NÃO armazenam dados de cartão)

│   └── Security Group: Allow 443 from ALB only

│

└── Private Subnet \- CDE (10.0.3.0/24)

    ├── Application Servers (processam dados de cartão)

    ├── Database (RDS com TDE)

    ├── Security Group: Allow 3306 from App Servers only

    └── NACL: Deny all inbound except from DMZ

\`\`\`

\*\*Evidências para Auditoria\*\*:

\- Exports de Security Groups com justificativas

\- Flow Logs habilitados e retidos por 1 ano

\- Screenshots de VPC peering/Transit Gateway configs

\- Documentação de revisão semestral

*\#\#\#\# Azure*

\*\*Componentes Equivalentes\*\*:

\- \*\*Network Security Groups (NSGs)\*\*: Equivalente a Security Groups

\- \*\*Azure Firewall\*\*: Firewall gerenciado nativo

\- \*\*Application Gateway \+ WAF\*\*: Balanceador L7 com proteção

\- \*\*VNet Peering\*\*: Segmentação entre redes virtuais

\*\*Exemplo\*\*:

\`\`\`

VNet: 10.1.0.0/16

│

├── Frontend Subnet (10.1.1.0/24)

│   └── NSG: Allow 443 from Internet

│

├── Application Subnet (10.1.2.0/24) \<\-- CDE

│   └── NSG: Allow 443 from Frontend only

│       Deny all other inbound

│

└── Database Subnet (10.1.3.0/24) \<\-- CDE

    └── NSG: Allow 1433 from Application only

        Service Endpoints enabled

---

## **Requisito 2: Apply Secure Configurations to All System Components** {#requisito-2:-apply-secure-configurations-to-all-system-components}

### **Objetivo Principal** {#objetivo-principal-1}

Eliminar vulnerabilidades conhecidas causadas por configurações padrão inseguras de fabricantes (senhas, servi

Continuar

8 de jan.

ços desnecessários, contas padrão).

### **O Que É Exigido** {#o-que-é-exigido}

#### **2.1 \- Processos de Hardening** {#2.1---processos-de-hardening}

**Sub-requisitos chave**:

* **2.2.1**: Desenvolver configuration standards baseados em benchmarks (CIS, NIST)  
* **2.2.2**: **Alterar TODAS senhas/parâmetros padrão antes de deployment**  
* **2.2.3**: Criptografia forte para acesso administrativo (no SSH, no telnet)  
* **2.2.4**: Inventário de componentes do sistema  
* **2.2.5**: Remover/desabilitar serviços, protocolos, daemons desnecessários  
* **2.2.7**: Criptografar todo tráfego administrativo não-console

**v4.0 Novo**:

* **2.3.2**: Sem uso de wireless no CDE, a menos que necessário ao negócio e documentado

---

### **Exemplo Prático: Certo vs. Errado** {#exemplo-prático:-certo-vs.-errado-1}

#### **❌ ERRADO \- Servidor Web Padrão** {#❌-errado---servidor-web-padrão}

bash

*\# Apache instalado com configuração default*

apt install apache2

systemctl start apache2

*\# PROBLEMAS:*

*\# 1\. Usuário "www-data" com senha padrão ou sem senha*

*\# 2\. ServerTokens Full \- expõe versão*

*\# 3\. Módulos desnecessários habilitados (mod\_status, mod\_info)*

*\# 4\. Directory listing habilitado*

*\# 5\. Erro pages revelam informações do sistema*

apache

\# /etc/apache2/apache2.conf \- CONFIG INSEGURA

ServerTokens Full  \# ❌ Expõe "Apache/2.4.52 (Ubuntu)"

ServerSignature On \# ❌ Mostra versão em páginas de erro

\<Directory /var/www/\>

    Options Indexes FollowSymLinks \# ❌ Indexes permite listar diretórios

\</Directory\>

---

#### **✅ CORRETO \- Servidor Web Hardened** {#✅-correto---servidor-web-hardened}

bash

*\# 1\. Instalar seguindo CIS Benchmark*

apt install apache2

*\# 2\. Alterar senha do usuário padrão*

passwd www-data

*\# Definir senha forte de 12+ caracteres ou DESABILITAR login*

*\# 3\. Remover módulos desnecessários*

a2dismod status

a2dismod autoindex

a2dismod info

*\# 4\. Aplicar hardening de configuração*

apache

\# /etc/apache2/apache2.conf \- CONFIG SEGURA

\# Ocultar informação de versão

ServerTokens Prod           \# ✅ Mostra apenas "Apache"

ServerSignature Off         \# ✅ Remove versão de páginas de erro

TraceEnable Off            \# ✅ Previne XST attacks

\# Desabilitar directory listing

\<Directory /var/www/\>

    Options \-Indexes \+FollowSymLinks  \# ✅ Sem listagem de diretórios

    AllowOverride None

    Require all granted

\</Directory\>

\# Headers de segurança

Header always set X-Frame-Options "DENY"

Header always set X-Content-Type-Options "nosniff"

Header always set Strict-Transport-Security "max-age=31536000; includeSubDomains"

\# Limitar tamanho de request (prevenir DoS)

LimitRequestBody 1048576    \# 1MB máximo

\# Timeout agressivo

Timeout 60

\`\`\`

\*\*Documentação associada\*\*:

\`\`\`

Baseline de Configuração: Apache 2.4 Web Server

Baseado em: CIS Apache HTTP Server 2.4 Benchmark v2.0

Revisado em: 15/01/2025

Próxima revisão: 15/07/2025

Responsável: Equipe de Infraestrutura

Desvios aprovados:

\- Nenhum

Versão aprovada: Apache 2.4.52 (LTS)

Justificativa: Suporte de segurança até 2027

---

### **Exemplo Cloud: AWS EC2 Hardening** {#exemplo-cloud:-aws-ec2-hardening}

#### **❌ ERRADO \- EC2 com AMI Padrão** {#❌-errado---ec2-com-ami-padrão}

yaml

*\# Launch Template \- INSEGURO*

Resources:

  WebServerLaunchTemplate:

    Type: AWS::EC2::LaunchTemplate

    Properties:

      ImageId: ami-0abcdef1234567890  *\# ❌ AMI pública padrão Ubuntu*

      InstanceType: t3.medium

      KeyName: my-key                 *\# ❌ Chave SSH genérica*

      SecurityGroupIds:

        \- sg-12345                    *\# ❌ Security group permissivo*

      *\# ❌ SEM user data para hardening*

      *\# ❌ SEM IMDSv2 enforcement*

      *\# ❌ SEM encryption de EBS*

---

#### **✅ CORRETO \- EC2 Hardened com CIS** {#✅-correto---ec2-hardened-com-cis}

yaml

*\# Launch Template \- SEGURO*

Resources:

  WebServerLaunchTemplate:

    Type: AWS::EC2::LaunchTemplate

    Properties:

      LaunchTemplateName: WebServer-CDE-v1

      

      *\# ✅ AMI personalizada com CIS Benchmark*

      ImageId: ami-custom-hardened-001  

      InstanceType: t3.medium

      

      *\# ✅ Chave SSH específica para CDE, rotacionada trimestralmente*

      KeyName: cde-webserver-2025q1

      

      *\# ✅ Security Group restritivo*

      SecurityGroupIds:

        \- sg-cde-webserver-https-only

      

      *\# ✅ IAM Instance Profile com mínimo privilégio*

      IamInstanceProfile:

        Arn: \!GetAtt WebServerInstanceProfile.Arn

      

      *\# ✅ Metadata options \- IMDSv2 obrigatório*

      MetadataOptions:

        HttpTokens: required              *\# Força IMDSv2*

        HttpPutResponseHopLimit: 1        *\# Previne SSRF*

      

      *\# ✅ Criptografia de volume*

      BlockDeviceMappings:

        \- DeviceName: /dev/xvda

          Ebs:

            Encrypted: true

            KmsKeyId: \!Ref CDE-KMS-Key

            VolumeSize: 20

            VolumeType: gp3

      

      *\# ✅ User Data para hardening adicional*

      UserData:

        Fn::Base64: \!Sub |

          \#\!/bin/bash

          \# Atualizar sistema

          apt update && apt upgrade \-y

          

          *\# Alterar senha padrão ubuntu*

          echo 'ubuntu:${RandomPassword}' | chpasswd

          

          *\# Instalar CloudWatch Agent para logs*

          wget https://s3.amazonaws.com/amazoncloudwatch-agent/ubuntu/amd64/latest/amazon-cloudwatch-agent.deb

          dpkg \-i amazon-cloudwatch-agent.deb

          

          *\# Configurar auditd (Req. 10\)*

          apt install auditd \-y

          systemctl enable auditd

          

          *\# Desabilitar serviços desnecessários*

          systemctl disable bluetooth

          systemctl disable cups

          

          *\# Aplicar STIG/CIS hardening*

          /opt/hardening-script.sh

          

          *\# Registrar no Systems Manager para patch management*

          snap install amazon-ssm-agent \--classic

**Complemento: AWS Systems Manager \- Patch Baseline**

yaml

*\# Patch Baseline para Req. 6.3.3 (patches críticos em 30 dias)*

Resources:

  CDE-PatchBaseline:

    Type: AWS::SSM::PatchBaseline

    Properties:

      Name: CDE-Critical-Patches

      OperatingSystem: UBUNTU

      ApprovalRules:

        PatchRules:

          \- ApproveAfterDays: 7           *\# ✅ Patches críticos em 7 dias*

            ComplianceLevel: CRITICAL

            EnableNonSecurity: false

            PatchFilterGroup:

              PatchFilters:

                \- Key: CLASSIFICATION

                  Values:

                    \- Security

                \- Key: SEVERITY

                  Values:

                    \- Critical

                    \- Important

---

## **Requisito 3: Protect Stored Account Data** {#requisito-3:-protect-stored-account-data}

### **Objetivo Principal** {#objetivo-principal-2}

Proteger dados de cartão armazenados através de criptografia e minimizar armazenamento desnecessário.

### **Regra de Ouro: NÃO ARMAZENE SE NÃO PRECISAR** {#regra-de-ouro:-não-armazene-se-não-precisar}

O PCI-DSS proíbe o armazenamento de:

* **CVV/CVC** (código de segurança) \- NUNCA, nem criptografado  
* **Dados completos da tarja magnética** \- NUNCA  
* **PIN/PIN Block** \- NUNCA (exceto processadores autorizados)

### **O Que É Exigido** {#o-que-é-exigido-1}

#### **3.1 \- Política de Retenção** {#3.1---política-de-retenção}

* **3.3.1**: Limitar armazenamento de PAN ao mínimo necessário  
* **3.3.2**: Não armazenar sensitive authentication data após autorização  
* **3.3.3**: Mascarar PAN quando exibido (mostrar apenas últimos 4 dígitos)

#### **3.4 \- Criptografia de PAN** {#3.4---criptografia-de-pan}

**Sub-requisitos chave**:

* **3.5.1**: Criptografia de disco/banco de dados onde PAN é armazenado  
* **3.6.1**: Procedimentos de gerenciamento de chaves criptográficas  
* **3.6.1.1**: Chaves diferentes para produção vs. teste  
* **3.6.1.2**: Acesso a chaves restrito ao mínimo de pessoas necessárias

**v4.0 Novos**:

* **3.5.1.1**: Chaves criptográficas armazenadas de forma segura (HSM ou KMS)  
* **3.5.1.3**: Chaves não armazenadas em código-fonte ou scripts

---

### **Exemplo Prático: Certo vs. Errado** {#exemplo-prático:-certo-vs.-errado-2}

#### **❌ ERRADO \- Armazenamento Inseguro de Cartões** {#❌-errado---armazenamento-inseguro-de-cartões}

python

*\# app.py \- CÓDIGO INSEGURO \- NÃO FAZER\!*

import mysql.connector

def processar\_pagamento(numero\_cartao, cvv, validade, nome):

    db \= mysql.connector.connect(

        host\="localhost",

        user\="app",

        password\="app123",  *\# ❌ Senha hardcoded*

        database\="ecommerce"

    )

    cursor \= db.cursor()

    

    *\# ❌ CRÍTICO: Armazenando PAN, CVV e dados sensíveis em claro*

    query \= """

    INSERT INTO pagamentos (numero\_cartao, cvv, validade, nome\_titular, valor)

    VALUES (%s, %s, %s, %s, %s)

    """

    cursor.execute(query, (numero\_cartao, cvv, validade, nome, 100.00))

    

    *\# ❌ Logando dados sensíveis*

    print(f"Pagamento processado: {numero\_cartao} \- {cvv}")

    

    db.commit()

    return "Sucesso"

*\# ❌ Função de exibição mostra cartão completo*

def listar\_pagamentos():

    cursor.execute("SELECT numero\_cartao, nome\_titular, valor FROM pagamentos")

    for (cartao, nome, valor) in cursor:

        print(f"{nome}: {cartao} \- R${valor}")  *\# ❌ Expõe PAN completo*

**Problemas Críticos**:

1. ❌ Armazena CVV (PROIBIDO pelo PCI-DSS)  
2. ❌ PAN armazenado em texto claro  
3. ❌ Senha de banco hardcoded  
4. ❌ Logs contêm PAN e CVV  
5. ❌ Sem criptografia de coluna/disco  
6. ❌ Exibe PAN completo na interface

---

#### **✅ CORRETO \- Tokenização com Gateway de Pagamento** {#✅-correto---tokenização-com-gateway-de-pagamento}

**Abordagem Recomendada**: **NÃO ARMAZENE** \- Use tokenização

python

*\# app.py \- CÓDIGO SEGURO COM TOKENIZAÇÃO*

import stripe

import os

from cryptography.fernet import Fernet

*\# ✅ API key em variável de ambiente (ou AWS Secrets Manager)*

stripe.api\_key \= os.environ.get('STRIPE\_SECRET\_KEY')

def processar\_pagamento\_seguro(stripe\_token, valor\_centavos):

    """

    stripe\_token: Token gerado pelo Stripe.js no navegador

    Cliente NUNCA envia PAN para nosso servidor

    """

    

    try:

        *\# ✅ Criar cobrança usando token (PAN nunca toca nosso servidor)*

        charge \= stripe.Charge.create(

            amount\=valor\_centavos,

            currency\="brl",

            source\=stripe\_token,

            description\="Compra XYZ"

        )

        

        *\# ✅ Armazenar apenas referências seguras*

        armazenar\_transacao\_segura(

            transaction\_id\=charge.id,           *\# ✅ ID externo*

            last4\=charge.payment\_method\_details.card.last4,  *\# ✅ Apenas últimos 4*

            brand\=charge.payment\_method\_details.card.brand,  *\# Visa, Mastercard*

            valor\=valor\_centavos

        )

        

        *\# ✅ Log seguro (sem dados sensíveis)*

        logger.info(f"Transação aprovada: {charge.id} \- Last4: {charge.payment\_method\_details.card.last4}")

        

        return {"status": "aprovado", "transaction\_id": charge.id}

        

    except stripe.error.CardError as e:

        *\# ✅ Erro sem expor dados de cartão*

        logger.warning(f"Cartão recusado: {e.error.code}")

        return {"status": "recusado", "motivo": e.user\_message}

def armazenar\_transacao\_segura(transaction\_id, last4, brand, valor):

    """

    Armazena apenas metadados seguros

    PAN real permanece apenas no gateway (Stripe)

    """

    db \= get\_database\_connection()  *\# ✅ Conexão segura com credenciais do KMS*

    cursor \= db.cursor()

    

    query \= """

    INSERT INTO transacoes (

        gateway\_transaction\_id, 

        card\_last4, 

        card\_brand, 

        valor\_centavos, 

        created\_at

    ) VALUES (%s, %s, %s, %s, NOW())

    """

    

    *\# ✅ Nenhum dado sensível armazenado*

    cursor.execute(query, (transaction\_id, last4, brand, valor))

    db.commit()

*\# Frontend \- Stripe.js (executado no navegador do cliente)*

html

*\<\!-- checkout.html \- Cliente envia PAN direto para Stripe \--\>*

\<script src\="https://js.stripe.com/v3/"\>\</script\>

\<script\>

  const stripe \= Stripe('pk\_live\_...');  *// ✅ Publishable key (seguro expor)*


  const cardElement \= stripe.elements().create('card');

  cardElement.mount('\#card-element');


  form.addEventListener('submit', async (e) \=\> {

    e.preventDefault();

    

    *// ✅ PAN vai DIRETO do navegador para Stripe (nunca passa pelo seu servidor)*

    const {token, error} \= await stripe.createToken(cardElement);

    

    if (error) {

      displayError(error.message);

    } else {

      *// ✅ Envia apenas TOKEN para seu backend*

      fetch('/api/pagamento', {

        method: 'POST',

        body: JSON.stringify({stripe\_token: token.id, valor: 10000}),

        headers: {'Content-Type': 'application/json'}

      });

    }

  });

\</script\>

**Resultado**: Você **NUNCA** vê, processa ou armazena PAN → SAQ A ou A-EP em vez de SAQ D.

---

#### **✅ ALTERNATIVA \- Se PRECISAR Armazenar (Billing Recorrente)** {#✅-alternativa---se-precisar-armazenar-(billing-recorrente)}

**Quando inevitável armazenar PAN** (ex: assinaturas com billing recorrente próprio):

python

*\# encryption\_service.py \- CRIPTOGRAFIA COM AWS KMS*

import boto3

import base64

from botocore.exceptions import ClientError

class PANEncryptionService:

    def \_\_init\_\_(self):

        self.kms\_client \= boto3.client('kms', region\_name\='us-east-1')

        *\# ✅ KMS Key ID dedicada para PAN (não reutilizar para outros dados)*

        self.kms\_key\_id \= os.environ.get('PAN\_KMS\_KEY\_ID')

    

    def encrypt\_pan(self, plaintext\_pan):

        """

        Criptografa PAN usando AWS KMS

        KMS gerencia rotação automática de chaves

        """

        try:

            *\# ✅ Envelope encryption: KMS gera data key, criptografa PAN*

            response \= self.kms\_client.encrypt(

                KeyId\=self.kms\_key\_id,

                Plaintext\=plaintext\_pan.encode('utf-8'),

                EncryptionContext\={

                    'purpose': 'pan-storage',  *\# ✅ Contexto adicional de segurança*

                    'environment': 'production'

                }

            )

            

            *\# Retorna ciphertext em base64*

            ciphertext\_blob \= base64.b64encode(response\['CiphertextBlob'\]).decode('utf-8')

            return ciphertext\_blob

            

        except ClientError as e:

            logger.error(f"Erro ao criptografar PAN: {e}")

            raise

    

    def decrypt\_pan(self, ciphertext\_b64):

        """

        Descriptografa PAN \- APENAS quando necessário para cobrança

        Acesso a esta função deve ser AUDITADO (Req. 10\)

        """

        try:

            ciphertext\_blob \= base64.b64decode(ciphertext\_b64)

            

            response \= self.kms\_client.decrypt(

                CiphertextBlob\=ciphertext\_blob,

                EncryptionContext\={

                    'purpose': 'pan-storage',

                    'environment': 'production'

                }

            )

            

            *\# ✅ Log de auditoria (sem incluir PAN)*

            logger.info(f"PAN descriptografado para cobrança. User: {get\_current\_user()}")

            

            return response\['Plaintext'\].decode('utf-8')

            

        except ClientError as e:

            logger.error(f"Falha ao descriptografar PAN: {e}")

            raise

*\# Uso seguro*

encryption\_service \= PANEncryptionService()

def armazenar\_cartao\_billing\_recorrente(pan, customer\_id):

    """

    Apenas para casos onde tokenização não é viável

    Requer justificativa de negócio e aprovação do QSA

    """

    

    *\# ✅ Criptografar antes de armazenar*

    encrypted\_pan \= encryption\_service.encrypt\_pan(pan)

    

    *\# ✅ Armazenar apenas últimos 4 dígitos em claro para exibição*

    last4 \= pan\[\-4:\]

    

    db \= get\_database\_connection()

    cursor \= db.cursor()

    

    *\# ✅ Tabela com criptografia em repouso (RDS TDE ou KMS encryption)*

    query \= """

    INSERT INTO customer\_payment\_methods (

        customer\_id,

        encrypted\_pan,      \-- ✅ Criptografado via KMS

        last4,              \-- ✅ Apenas últimos 4 em claro

        created\_at

    ) VALUES (%s, %s, %s, NOW())

    """

    cursor.execute(query, (customer\_id, encrypted\_pan, last4))

    db.commit()

    

    *\# ✅ Limpar variável da memória imediatamente*

    del pan

**Configuração AWS KMS**:

yaml

*\# kms-key.yaml \- Chave KMS dedicada para PAN*

Resources:

  PANEncryptionKey:

    Type: AWS::KMS::Key

    Properties:

      Description: "Chave dedicada para criptografia de PAN (Req. 3.5.1)"

      KeyPolicy:

        Version: '2012-10-17'

        Statement:

          *\# ✅ Apenas serviços específicos podem usar a chave*

          \- Sid: "Permitir uso apenas pelo serviço de billing"

            Effect: Allow

            Principal:

              AWS: \!GetAtt BillingServiceRole.Arn

            Action:

              \- kms:Encrypt

              \- kms:Decrypt

            Resource: '\*'

            Condition:

              StringEquals:

                'kms:EncryptionContext:purpose': 'pan-storage'

          

          *\# ✅ Auditores podem ver uso mas não descriptografar*

          \- Sid: "Permitir auditoria"

            Effect: Allow

            Principal:

              AWS: \!GetAtt AuditorRole.Arn

            Action:

              \- kms:DescribeKey

              \- kms:GetKeyPolicy

              \- kms:ListGrants

            Resource: '\*'

      

      *\# ✅ Rotação automática anual (Req. 3.6.4)*

      EnableKeyRotation: true

**Database-level Encryption (MySQL)**:

sql

*\-- ✅ Tabela com criptografia adicional de coluna*

CREATE TABLE customer\_payment\_methods (

    id INT AUTO\_INCREMENT PRIMARY KEY,

    customer\_id INT NOT NULL,

    encrypted\_pan VARBINARY(512) NOT NULL,  *\-- ✅ Já criptografado pelo KMS*

    last4 CHAR(4) NOT NULL,

    created\_at DATETIME NOT NULL,

    INDEX idx\_customer (customer\_id)

) ENGINE\=InnoDB 

  ROW\_FORMAT\=COMPRESSED        *\-- ✅ Compressão adicional*

  ENCRYPTION\='Y';              *\-- ✅ TDE (Transparent Data Encryption) ativado*

---

### **Comparação: Tokenização vs. Criptografia** {#comparação:-tokenização-vs.-criptografia}

| Aspecto | Tokenização (Recomendado) | Criptografia Própria |
| ----- | ----- | ----- |
| **Escopo PCI** | Reduz drasticamente (SAQ A/A-EP) | Escopo completo (SAQ D) |
| **Complexidade** | Baixa (terceirizado) | Alta (gerenciar chaves, HSM) |
| **Custo** | Taxa por transação (\~2-3%) | Infraestrutura \+ compliance |
| **Risco** | Transferido para gateway | Sua responsabilidade total |
| **Auditoria** | Focada em integração | Auditoria completa de cripto |
| **Quando usar** | 95% dos casos | Requisitos regulatórios específicos |

**Recomendação QSA**: A menos que tenha requisitos muito específicos (ex: processadora própria, regulamentações setoriais), **sempre prefira tokenização**.

---

## **Requisito 4: Protect Cardholder Data with Strong Cryptography During Transmission Over Open, Public Networks** {#requisito-4:-protect-cardholder-data-with-strong-cryptography-during-transmission-over-open,-public-networks}

### **Objetivo Principal** {#objetivo-principal-3}

Garantir que dados de cartão são criptografados durante transmissão em redes públicas (internet).

### **O Que É Exigido** {#o-que-é-exigido-2}

#### **4.2 \- Criptografia em Trânsito** {#4.2---criptografia-em-trânsito}

**Sub-requisitos chave**:

* **4.2.1**: Usar criptografia forte (TLS 1.2+, proibido SSL, TLS 1.0/1.1)  
* **4.2.1.1**: Implementar certificados confiáveis e válidos  
* **4.2.1.2**: Suportar apenas cipher suites fortes (sem RC4, DES, 3DES)

**v4.0 Mudanças**:

* **4.2.2**: PAN nunca enviado via tecnologias de mensagem de usuário final (email, SMS, chat) mesmo se criptografado

---

### **Exemplo Prático: Certo vs. Errado** {#exemplo-prático:-certo-vs.-errado-3}

#### **❌ ERRADO \- Configuração TLS Fraca** {#❌-errado---configuração-tls-fraca}

nginx

*\# nginx.conf \- CONFIGURAÇÃO INSEGURA*

server {

    listen 443 ssl;

    server\_name pagamento.exemplo.com;

    

    *\# ❌ Certificado auto-assinado*

    ssl\_certificate /etc/nginx/ssl/self-signed.crt;

    ssl\_certificate\_key /etc/nginx/ssl/self-signed.key;

    

    *\# ❌ TLS 1.0 e 1.1 habilitados (vulneráveis)*

    ssl\_protocols TLSv1 TLSv1.1 TLSv1.2;

    

    *\# ❌ Cipher suites fracos habilitados*

    ssl\_ciphers 'HIGH:\!aNULL:\!MD5:\!RC4:\!DES';

    

    *\# ❌ Sem HSTS*

    *\# ❌ Sem prefer\_server\_ciphers*

}

---

#### **✅ CORRETO \- Configuração TLS Moderna e Segura** {#✅-correto---configuração-tls-moderna-e-segura}

nginx

*\# nginx.conf \- CONFIGURAÇÃO SEGURA (PCI-compliant)*

server {

    listen 443 ssl http2;

    server\_name pagamento.exemplo.com;

    

    *\# ✅ Certificado de CA confiável (Let's Encrypt, DigiCert)*

    ssl\_certificate /etc/letsencrypt/live/pagamento.exemplo.com/fullchain.pem;

    ssl\_certificate\_key /etc/letsencrypt/live/pagamento.exemplo.com/privkey.pem;

    

    *\# ✅ APENAS TLS 1.2 e 1.3 (v4.0 exige TLS 1.2 mínimo)*

    ssl\_protocols TLSv1.2 TLSv1.3;

    

    *\# ✅ Cipher suites fortes (Perfect Forward Secrecy)*

    ssl\_ciphers 'ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305';

    ssl\_prefer\_server\_ciphers on;

    

    *\# ✅ HSTS \- Force HTTPS por 1 ano*

    add\_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;

    

    *\# ✅ OCSP Stapling para validação de certificado*

    ssl\_stapling on;

    ssl\_stapling\_verify on;

    ssl\_trusted\_certificate /etc/letsencrypt/live/pagamento.exemplo.com/chain.pem;

    

    *\# ✅ Session settings*

    ssl\_session\_timeout 1d;

    ssl\_session\_cache shared:SSL:50m;

    ssl\_session\_tickets off;

    

    *\# ✅ Headers de segurança adicionais*

    add\_header X-Frame-Options "DENY" always;

    add\_header X-Content-Type-Options "nosniff" always;

    add\_header X-XSS-Protection "1; mode=block" always;

    

    *\# ✅ CSP para proteção contra e-skimming (Req. 6.4.3)*

    add\_header Content-Security-Policy "default-src 'self'; script-src 'self' https://js.stripe.com; frame-src https://js.stripe.com;" always;

    

    location / {

        proxy\_pass http://localhost:3000;

        

        *\# ✅ Proxy headers seguros*

        proxy\_set\_header Host $host;

        proxy\_set\_header X-Real-IP $remote\_addr;

        proxy\_set\_header X-Forwarded-For $proxy\_add\_x\_forwarded\_for;

        proxy\_set\_header X-Forwarded-Proto $scheme;

    }

}

*\# ✅ Redirect de HTTP para HTTPS*

server {

    listen 80;

    server\_name pagamento.exemplo.com;

    return 301 https://$server\_name$request\_uri;

}

**Validação**:

bash

*\# Testar configuração SSL/TLS*

ssllabs.com/ssltest/  *\# Deve obter nota A ou A+*

*\# Ou usar ferramenta CLI*

testssl.sh https://pagamento.exemplo.com

---

### **Impacto Cloud: AWS Application Load Balancer** {#impacto-cloud:-aws-application-load-balancer}

yaml

*\# ALB com TLS 1.2+ \- CloudFormation*

Resources:

  PaymentALB:

    Type: AWS::ElasticLoadBalancingV2::LoadBalancer

    Properties:

      Name: payment-alb

      Subnets:

        \- \!Ref PublicSubnet1

        \- \!Ref PublicSubnet2

      SecurityGroups:

        \- \!Ref ALBSecurityGroup

      

  HTTPSListener:

    Type: AWS::ElasticLoadBalancingV2::Listener

    Properties:

      LoadBalancerArn: \!Ref PaymentALB

      Port: 443

      Protocol: HTTPS

      

      *\# ✅ Certificado do ACM (AWS Certificate Manager)*

      Certificates:

        \- CertificateArn: \!Ref SSLCertificate

      

      *\# ✅ Security Policy com TLS 1.2+ apenas*

      SslPolicy: ELBSecurityPolicy-TLS-1-2-Ext-2018-06  *\# TLS 1.2+ apenas*

      

      DefaultActions:

        \- Type: forward

          TargetGroupArn: \!Ref PaymentTargetGroup


  *\# ✅ Redirect HTTP → HTTPS*

  HTTPListener:

    Type: AWS::ElasticLoadBalancingV2::Listener

    Properties:

      LoadBalancerArn: \!Ref PaymentALB

      Port: 80

      Protocol: HTTP

      DefaultActions:

        \- Type: redirect

          RedirectConfig:

            Protocol: HTTPS

            Port: '443'

            StatusCode: HTTP\_301

---

## **Requisito 5-6: Protect All Systems and Networks from Malicious Software and Develop and Maintain Secure Systems and Software** {#requisito-5-6:-protect-all-systems-and-networks-from-malicious-software-and-develop-and-maintain-secure-systems-and-software}

### **Requisito 5: Antimalware** {#requisito-5:-antimalware}

**Objetivo**: Proteger sistemas de malware que pode comprometer dados de cartão.

**Sub-requisitos chave**:

* **5.2.1**: Antimalware em todos os sistemas suscetíveis (servidores, workstations)  
* **5.2.3**: Não desabilitável por usuários (exceto administradores com justificativa)  
* **5.3.2**: Atualizações automáticas e scans periódicos

**v4.0 Novo**:

* **5.3.4**: Scans de malware em dispositivos removíveis antes de uso

---

### **Requisito 6: Código Seguro e Gestão de Vulnerabilidades** {#requisito-6:-código-seguro-e-gestão-de-vulnerabilidades}

**Objetivo**: Prevenir vulnerabilidades em aplicações personalizadas.

#### **6.2 \- Identificar e Corrigir Vulnerabilidades** {#6.2---identificar-e-corrigir-vulnerabilidades}

**Sub-requisitos chave**:

* **6.3.1**: Inventário de componentes de software (bibliotecas, frameworks)  
* **6.3.2**: Manter todos os componentes atualizados  
* **6.3.3**:

Continuar

8 de jan.

**Patches críticos em 30 dias**, alto em 90 dias

#### **6.4 \- Desenvolver Código Seguro** {#6.4---desenvolver-código-seguro}

**v4.0 Novos Requisitos de E-Skimming**:

* **6.4.3**: Proteger scripts de páginas de pagamento contra adulteração  
  * Implementar CSP (Content Security Policy)  
  * Usar SRI (Subresource Integrity) para scripts externos  
  * Autorizar apenas scripts necessários

**Implementação**:

html

*\<\!-- checkout.html \- PROTEÇÃO CONTRA E-SKIMMING \--\>*

\<head\>

  *\<\!-- ✅ Content Security Policy rigoroso \--\>*

  \<meta http-equiv\="Content-Security-Policy" 

        content\="default-src 'self'; 

                 script-src 'self' https://js.stripe.com; 

                 frame-src https://js.stripe.com; 

                 connect-src 'self' https://api.stripe.com;

                 style-src 'self' 'unsafe-inline';"\>


  *\<\!-- ✅ Subresource Integrity \- valida hash do script \--\>*

  \<script src\="https://js.stripe.com/v3/" 

          integrity\="sha384-xBGGKQTnzRyZHZvAKxL59UxJZ5V3J3LHhYxS6y6S6y6S6y6S6y6S6y6S6y6S6y6S"

          crossorigin\="anonymous"\>\</script\>

\</head\>

**Monitoramento de Mudanças (Req. 11.6.1)**:

bash

*\# Script de FIM (File Integrity Monitoring) para páginas de checkout*

*\#\!/bin/bash*

*\# check-payment-page-integrity.sh*

*\# ✅ Calcular hash da página de checkout*

CHECKOUT\_HASH=$(sha256sum /var/www/html/checkout.html | awk '{print $1}')

*\# ✅ Comparar com baseline conhecido*

BASELINE\_HASH="a1b2c3d4e5f6..."  *\# Hash aprovado*

if \[ "$CHECKOUT\_HASH" \!= "$BASELINE\_HASH" \]; then

    *\# ✅ Alerta se mudança não autorizada detectada*

    echo "ALERTA: Checkout page alterada\! Possível e-skimming attack"

    *\# Enviar para SIEM, bloquear página, notificar equipe*

    aws sns publish \--topic-arn arn:aws:sns:us-east-1:123456:security-alerts \\

        \--message "Checkout page integrity violation detected"

fi

**Automatização com AWS Lambda**:

python

*\# lambda\_page\_integrity\_monitor.py \- Executa a cada 15 minutos*

import boto3

import hashlib

import requests

def lambda\_handler(event, context):

    """

    Monitora integridade de páginas de checkout (Req. 11.6.1)

    """

    

    *\# ✅ Baixar página de checkout*

    response \= requests.get('https://pagamento.exemplo.com/checkout')

    current\_hash \= hashlib.sha256(response.content).hexdigest()

    

    *\# ✅ Comparar com hash armazenado no SSM Parameter Store*

    ssm \= boto3.client('ssm')

    baseline\_param \= ssm.get\_parameter(Name\='/pci/checkout-page-hash', WithDecryption\=True)

    baseline\_hash \= baseline\_param\['Parameter'\]\['Value'\]

    

    if current\_hash \!= baseline\_hash:

        *\# ✅ Mudança detectada \- alertar equipe*

        sns \= boto3.client('sns')

        sns.publish(

            TopicArn\='arn:aws:sns:us-east-1:123456:pci-security',

            Subject\='CRITICAL: Payment Page Modified',

            Message\=f'Checkout page hash mismatch. Expected: {baseline\_hash}, Got: {current\_hash}'

        )

        

        *\# ✅ Opcional: Desabilitar página automaticamente*

        *\# cloudfront.create\_invalidation(...)*

        

    return {'statusCode': 200, 'body': 'Integrity check completed'}

---

## **Requisito 7-9: Restrict Access to System Components and Cardholder Data by Business Need to Know** {#requisito-7-9:-restrict-access-to-system-components-and-cardholder-data-by-business-need-to-know}

### **Requisito 7: Controle de Acesso Baseado em Função (RBAC)** {#requisito-7:-controle-de-acesso-baseado-em-função-(rbac)}

**Objetivo**: Garantir que apenas pessoas autorizadas tenham acesso a dados de cartão.

**Sub-requisitos chave**:

* **7.2.2**: Atribuir acesso baseado em cargo e função  
* **7.2.4**: Aprovação documentada de privilégios  
* **7.2.5-7.2.6**: Revisar privilégios a cada 6 meses

**Princípio de Menor Privilégio**: Dê acesso mínimo necessário ao trabalho.

---

### **Requisito 8: Identificar Usuários e Autenticar Acesso** {#requisito-8:-identificar-usuários-e-autenticar-acesso}

**Mudanças Críticas na v4.0**:

#### **8.3 \- Senhas Fortes** {#8.3---senhas-fortes}

* **8.3.6**: Mínimo de **12 caracteres** (era 7 na v3.2.1)  
* **8.3.7**: Trocar senhas a cada 90 dias (ou usar análise de risco para justificar período maior)  
* **8.3.10**: Rate limiting \- máximo de 10 tentativas de login

#### **8.4 \- MFA Expandido** {#8.4---mfa-expandido}

**MUDANÇA CRÍTICA**:

* **v3.2.1**: MFA apenas para acesso **remoto** ao CDE  
* **v4.0**: MFA para **TODO acesso** ao CDE, incluindo local/console

**8.4.2**: MFA obrigatório para:

* Acesso administrativo ao CDE  
* Acesso a bancos de dados com PAN  
* Acesso a servidores de aplicação  
* **Incluindo acesso via console local/físico**

**Exemplo Prático \- MFA com SSH \+ Google Authenticator**:

bash

*\# /etc/pam.d/sshd \- Configuração PAM para MFA*

*\# ✅ Exigir autenticação por chave SSH E código OTP*

auth required pam\_google\_authenticator.so

auth required pam\_permit.so

*\# /etc/ssh/sshd\_config*

ChallengeResponseAuthentication yes

AuthenticationMethods publickey,keyboard-interactive

**AWS IAM com MFA**:

json

{

  "Version": "2012-10-17",

  "Statement": \[

    {

      "Sid": "DenyAllExceptListedIfNoMFA",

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

    }

  \]

}

---

### **Requisito 9: Restringir Acesso Físico a Dados de Cartão** {#requisito-9:-restringir-acesso-físico-a-dados-de-cartão}

**Objetivo**: Proteger acesso físico a servidores, terminais POS, mídia com dados.

**Sub-requisitos chave**:

* **9.1.2**: Controles de acesso físico (badges, biometria)  
* **9.3.3**: Inventário de dispositivos que capturam PAN  
* **9.4.1**: Destruir mídias quando não mais necessárias (shredding, degaussing)

**Cloud Impact**: Para ambientes cloud, foco muda para:

* Controles de acesso lógico às instâncias  
* Proteção de snapshots e backups  
* Destruição segura de volumes EBS/discos

bash

*\# AWS \- Deletar volume EBS com dados de cartão de forma segura*

*\# ✅ Criar snapshot final criptografado antes de deletar*

aws ec2 create-snapshot \--volume-id vol-123456 \--description "Final backup antes de destruição"

*\# ✅ Deletar volume*

aws ec2 delete-volume \--volume-id vol-123456

*\# ✅ AWS automaticamente zera os blocos (Req. 9.4.1 satisfeito)*

*\# Não precisa de degaussing físico em cloud*

---

## **Requisito 10-11: Log All Access and Regularly Monitor and Test Networks** {#requisito-10-11:-log-all-access-and-regularly-monitor-and-test-networks}

### **Requisito 10: Log e Monitorar Todos os Acessos** {#requisito-10:-log-e-monitorar-todos-os-acessos}

**Objetivo**: Detectar e investigar incidentes através de logs detalhados.

**Sub-requisitos chave**:

* **10.2.1**: Registrar todos os acessos individuais a dados de cartão  
* **10.2.2**: Todas ações administrativas  
* **10.3.4**: Sincronizar relógios com NTP  
* **10.4.1**: Revisar logs diariamente (ou via sistema automatizado)

**v4.0 Novo**:

* **10.4.1.1**: Processos automatizados para detectar anomalias em logs

**Exemplo AWS CloudWatch \+ SIEM**:

yaml

*\# CloudWatch Logs com alertas automáticos*

Resources:

  CDELogGroup:

    Type: AWS::Logs::LogGroup

    Properties:

      LogGroupName: /pci/cde-access-logs

      RetentionInDays: 365  *\# ✅ Req. 10.5.1 \- reter por 1 ano*


  *\# ✅ Métrica de filtro para acessos suspeitos a dados de cartão*

  UnauthorizedPANAccessMetric:

    Type: AWS::Logs::MetricFilter

    Properties:

      LogGroupName: \!Ref CDELogGroup

      FilterPattern: '\[timestamp, request\_id, event\_type=SELECT, table=payment\_methods, user\!=billing\_service\]'

      MetricTransformations:

        \- MetricName: UnauthorizedPANAccess

          MetricNamespace: PCI/Security

          MetricValue: '1'


  *\# ✅ Alerta quando métrica é acionada*

  UnauthorizedAccessAlarm:

    Type: AWS::CloudWatch::Alarm

    Properties:

      AlarmName: PCI-UnauthorizedPANAccess

      MetricName: UnauthorizedPANAccess

      Namespace: PCI/Security

      Statistic: Sum

      Period: 300

      EvaluationPeriods: 1

      Threshold: 1

      ComparisonOperator: GreaterThanOrEqualToThreshold

      AlarmActions:

        \- \!Ref SecurityTeamSNSTopic

---

### **Requisito 11: Testes de Segurança Regulares** {#requisito-11:-testes-de-segurança-regulares}

**Objetivo**: Identificar vulnerabilidades através de testes proativos.

#### **11.3 \- Testes de Penetração** {#11.3---testes-de-penetração}

* **11.3.1**: Pen test anual externo por terceiro qualificado  
* **11.3.2**: Pen test interno anual  
* **11.3.3**: Pen test após mudanças significativas

#### **11.4 \- Detecção de Intrusão/Prevenção** {#11.4---detecção-de-intrusão/prevenção}

* **11.4.1**: IDS/IPS em pontos críticos da rede  
* **11.4.6** (v4.0 NOVO): **Validação de segmentação através de pen test**

#### **11.5 \- Monitoramento de Integridade de Arquivos (FIM)** {#11.5---monitoramento-de-integridade-de-arquivos-(fim)}

* **11.5.1**: FIM em arquivos críticos do CDE

**Exemplo \- OSSEC FIM**:

xml

*\<\!-- ossec.conf \- File Integrity Monitoring \--\>*

\<syscheck\>

  \<frequency\>7200\</frequency\>  *\<\!-- Verificar a cada 2 horas \--\>*


  *\<\!-- ✅ Monitorar arquivos de aplicação de pagamento \--\>*

  \<directories check\_all\="yes" realtime\="yes"\>/var/www/payment-app\</directories\>


  *\<\!-- ✅ Monitorar configurações de sistema \--\>*

  \<directories check\_all\="yes"\>/etc/nginx\</directories\>

  \<directories check\_all\="yes"\>/etc/ssh\</directories\>


  *\<\!-- ✅ Ignorar arquivos temporários \--\>*

  \<ignore\>/var/www/payment-app/logs\</ignore\>


  *\<\!-- ✅ Alertar imediatamente sobre mudanças \--\>*

  \<alert\_new\_files\>yes\</alert\_new\_files\>

\</syscheck\>

\`\`\`

\#\#\#\# 11.6 \- Detecção de E-Skimming (v4.0 NOVO)

\- \*\*11.6.1\*\*: Sistema para detectar mudanças não autorizadas em páginas de pagamento

  \- Change detection mechanism

  \- File integrity monitoring

  \- Comparação com versão aprovada

\*\*Já coberto anteriormente com exemplo de Lambda para monitoramento\*\*.

\---

\#\# Requisito 12: Support Information Security with Organizational Policies and Programs

\*\*Objetivo\*\*: Estabelecer governança e cultura de segurança.

\*\*Sub-requisitos chave\*\*:

\- \*\*12.1.1\*\*: Política de segurança da informação revisada anualmente

\- \*\*12.3.1\*\*: Lista de service providers com PCI-DSS válido

\- \*\*12.5.2\*\*: Treinamento de conscientização anual para todos os funcionários

\- \*\*12.6.1\*\*: Programa de consciência de segurança

\*\*v4.0 Novo\*\*:

\- \*\*12.3.2\*\*: Monitorar status de conformidade de service providers

\- \*\*12.10.7\*\*: Manter plano de resposta a incidentes com procedimentos específicos para vazamentos de dados de cartão

\---

\# 4\. Foco na Versão 4.0 \- Abordagem Personalizada vs. Definida

\#\# Defined Approach (Abordagem Tradicional)

\*\*Características\*\*:

\- Seguir instruções específicas do padrão

\- Implementar controles prescritos

\- Validação baseada em evidência de implementação

\*\*Quando Usar\*\*: 95% das organizações, especialmente se:

\- Infraestrutura tradicional (on-premises, VMs clássicas)

\- Primeira certificação PCI

\- Equipe com maturidade de segurança média

\---

\#\# Customized Approach (Abordagem Personalizada)

\*\*Conceito\*\*: Você define seus próprios controles desde que \*\*atinja o objetivo de controle\*\* do requisito.

\*\*Processo\*\*:

1\. Identificar o \*\*Customized Approach Objective\*\* do requisito

2\. Criar controles personalizados

3\. Conduzir \*\*Targeted Risk Analysis\*\* provando que seu controle mitiga os mesmos riscos

4\. Documentar exaustivamente

5\. QSA valida durante auditoria

\*\*Exemplo Prático\*\*:

\*\*Requisito 8.3.1 (Defined)\*\*: "Incorporar no mínimo 12 caracteres em senhas"

\*\*Customized Approach Objective\*\*: "Senhas difíceis de adivinhar ou quebrar por força bruta"

\*\*Controle Personalizado\*\*:

\- Eliminar senhas completamente

\- Implementar autenticação FIDO2/WebAuthn (hardware keys como YubiKey)

\- Targeted Risk Analysis comprova que:

  \- Hardware keys não são suscetíveis a brute force

  \- Não podem ser phished

  \- Requerem posse física \+ biometria

\*\*Documentação Necessária\*\*:

\`\`\`

Targeted Risk Analysis \- Requisito 8.3.1

Data: 15/01/2025

Risco Mitigado pelo Req. Original:

\- Senhas fracas suscetíveis a brute force

\- Senhas adivinhadas por atacantes

Controle Personalizado Implementado:

\- FIDO2 authentication com YubiKey 5 NFC

\- Sem uso de senhas em todo o CDE

Como o Controle Personalizado Mitiga o Risco:

\- Hardware keys possuem criptografia assimétrica

\- Ataque brute force não é aplicável (sem senha para quebrar)

\- Phishing resistente (chave valida domínio via TLS)

\- Requer posse física do dispositivo

\- Biometria adicional em alguns modelos

Testes de Eficácia:

\- Tentativa de login sem hardware key: Bloqueado

\- Tentativa de phishing: Chave não autentica em domínio falso

\- Perda de dispositivo sem biometria: Não consegue autenticar

Aprovado por: CISO João Silva

Data de Implementação: 01/12/2024

Próxima Revisão: 01/12/2025

\`\`\`

\*\*Quando Usar Customized Approach\*\*:

\- Ambientes cloud-native (Kubernetes, serverless)

\- Inovações tecnológicas não contempladas no Defined

\- Controles tradicionais impraticáveis ou menos eficazes

\*\*Advertência\*\*: Requer \*\*muito mais\*\* documentação e expertise. QSA precisa validar que você realmente atingiu o objetivo.

\---

\# 5\. Roteiro de Implementação (Roadmap Prático)

\#\# Fase 1: Definição de Escopo e Planejamento (Mês 1-2)

\#\#\# Passo 1.1: Inventariar Fluxos de Dados de Cartão

\*\*Objetivo\*\*: Identificar ONDE dados de cartão existem.

\*\*Ações\*\*:

1\. Mapear todos os canais de aceitação de pagamento:

   \- E-commerce (quais URLs)

   \- POS físico (quantos terminais, localizações)

   \- Call center (quantas estações)

   \- APIs/integrações

2\. Criar diagrama de fluxo de dados:

\`\`\`

\[Cliente\] → \[Checkout Web\] → \[Load Balancer\] → \[App Server\] 

                                                      ↓

                                              \[Payment Gateway\]

                                                      ↓

                                              \[Adquirente\]

\`\`\`

3\. Identificar TODOS os sistemas que:

   \- Armazenam PAN

   \- Processam PAN

   \- Transmitem PAN

   \- Têm acesso a sistemas acima

\*\*Entregas\*\*:

\- Network diagram detalhado

\- Data flow diagram (DFD)

\- Inventário de sistemas e componentes

\---

\#\#\# Passo 1.2: Definir o CDE (Cardholder Data Environment)

\*\*CDE\*\* \= Todos os sistemas que armazenam, processam ou transmitem PAN \+ sistemas conectados.

\*\*Estratégia de Redução de Escopo\*\*:

\*\*Antes da Redução\*\*:

\`\`\`

┌────────────────── CDE (Escopo Completo) ──────────────────┐

│                                                            │

│  \[Website\] ← \[App Servers\] ← \[Database\] ← \[Admin Panel\]  │

│      ↓             ↓              ↓             ↓          │

│  \[Firewall\] ← \[Load Balancer\] ← \[Backup Server\]          │

│                                                            │

│  Total: 25 servidores, 100 workstations                   │

└────────────────────────────────────────────────────────────┘

\`\`\`

\*\*Complexidade\*\*: SAQ D com 329 requisitos

\*\*Depois da Redução (Tokenização)\*\*:

\`\`\`

┌─────── Fora do Escopo ────────┐  ┌── Escopo Mínimo ──┐

│                               │  │                    │

│  \[Website (apenas exibe UI)\]  │  │  \[Stripe.js\]      │

│         ↓                     │  │        ↓           │

│  \[App Servers (recebe token)\] │  │  \[Stripe API\]     │

│         ↓                     │  │                    │

│  \[Database (armazena token)\]  │  └────────────────────┘

│                               │

│  PAN nunca entra na infra     │

└───────────────────────────────┘

\`\`\`

\*\*Complexidade\*\*: SAQ A com 22 requisitos

\*\*Técnicas de Redução\*\*:

| Técnica | Redução de Escopo | Custo | Complexidade |

|---------|-------------------|-------|--------------|

| \*\*Tokenização\*\* | 90% | Médio (taxa por transação) | Baixa |

| \*\*P2PE Validado\*\* | 85% | Alto (hardware específico) | Média |

| \*\*Segmentação de Rede\*\* | 50-70% | Baixo | Alta |

| \*\*Hosted Payment Page\*\* | 95% | Médio | Muito baixa |

\---

\#\#\# Passo 1.3: Escolher o SAQ Apropriado

Use o fluxograma da Seção 2.3 para determinar qual SAQ se aplica.

\*\*Decisão Crítica\*\*: Se você está em SAQ D, \*\*pare e reavalie\*\*:

\- Posso migrar para gateway terceirizado? (→ SAQ A)

\- Posso usar iframe embarcado? (→ SAQ A-EP)

\- Posso implementar P2PE? (→ SAQ P2PE)

\---

\#\# Fase 2: Gap Analysis (Mês 2-3)

\#\#\# Passo 2.1: Auditoria de Estado Atual

\*\*Para cada requisito aplicável, documente\*\*:

\- ✅ \*\*Compliant\*\*: Controle implementado e evidência disponível

\- ⚠️ \*\*Partial\*\*: Controle parcialmente implementado

\- ❌ \*\*Non-Compliant\*\*: Controle não existe

\- N/A: Não aplicável ao seu ambiente

\*\*Ferramenta\*\*:

\`\`\`

Requisito 1.2.1: Documentar regras de firewall com justificativas

Status: ❌ Non-Compliant

Gap: Regras existem mas sem documentação de justificativa

Remediação: Documentar cada regra com business justification

Responsável: Equipe de Rede

Prazo: 30 dias

Prioridade: Alta

---

### **Passo 2.2: Priorizar Gaps** {#passo-2.2:-priorizar-gaps}

**Critérios de Priorização**:

1. **Risco Alto** (remediar primeiro):  
   * Armazenamento de CVV/sensitive auth data  
   * Ausência de criptografia em trânsito (dados enviados em HTTP)  
   * Ausência de MFA em acesso administrativo  
   * PAN em texto claro em bancos de dados  
2. **Risco Médio**:  
   * Patches atrasados (\> 30 dias para críticos)  
   * Logs não revisados  
   * Senhas com \< 12 caracteres  
3. **Risco Baixo**:  
   * Documentação desatualizada  
   * Revisões de acesso atrasadas

---

## **Fase 3: Remediação (Mês 3-6)** {#fase-3:-remediação-(mês-3-6)}

### **Passo 3.1: Quick Wins (Primeiras 2 Semanas)** {#passo-3.1:-quick-wins-(primeiras-2-semanas)}

Itens que podem ser corrigidos rapidamente:

1. **Parar de armazenar CVV** (se estiver fazendo isso)  
   * Literalmente deleta a coluna do banco de dados  
   * Atualiza aplicação para não capturar/salvar  
2. **Implementar TLS 1.2+ mínimo**  
   * Atualizar configuração de webserver (já mostrado)  
3. **Trocar senhas padrão**  
   * Script para listar todos os sistemas e forçar troca  
4. **Habilitar MFA** em contas administrativas  
   * Google Authenticator para acesso SSH  
   * AWS IAM MFA para console

---

### **Passo 3.2: Implementações de Médio Prazo (Mês 1-3)** {#passo-3.2:-implementações-de-médio-prazo-(mês-1-3)}

1. **Segmentação de Rede**  
   * Isolar CDE em VLAN/subnet dedicado  
   * Firewalls entre CDE e outros segmentos  
   * Validar com scan de vulnerabilidades  
2. **File Integrity Monitoring (FIM)**  
   * Implementar OSSEC/Wazuh/AWS Systems Manager  
   * Monitorar arquivos críticos  
3. **Centralization de Logs**  
   * CloudWatch, Splunk, ou ELK Stack  
   * Reter por 1 ano mínimo  
4. **Patch Management Automatizado**  
   * AWS Systems Manager Patch Manager  
   * Ansible para on-premises

---

### **Passo 3.3: Projetos de Longo Prazo (Mês 3-6)** {#passo-3.3:-projetos-de-longo-prazo-(mês-3-6)}

1. **Tokenização/P2PE** (se aplicável)  
   * Migrar para Stripe/Adyen/PayPal  
   * Integrar e testar  
   * Remover código de processamento de cartão  
2. **Programa de Treinamento**  
   * Criar materiais de conscientização PCI  
   * Treinar todos os funcionários  
   * Documentar conclusão  
3. **Política e Documentação**  
   * Política de Segurança da Informação  
   * Políticas específicas (acesso, senha, etc.)  
   * Procedimentos operacionais

---

## **Fase 4: Validação e Certificação (Mês 6-7)** {#fase-4:-validação-e-certificação-(mês-6-7)}

### **Passo 4.1: Pre-Audit Readiness Check** {#passo-4.1:-pre-audit-readiness-check}

**2 meses antes da auditoria**:

1. Contratar QSA ou usar ferramenta de self-assessment  
2. Simular auditoria interna  
3. Identificar gaps finais  
4. Remediar urgentemente

---

### **Passo 4.2: Scans de Vulnerabilidade (ASV)** {#passo-4.2:-scans-de-vulnerabilidade-(asv)}

**Obrigatório trimestralmente**:

* Contratar ASV aprovado (lista em pcisecuritystandards.org)  
* Scan externo de todos os IPs públicos do CDE  
* Remediar vulnerabilidades encontradas  
* Re-scan até obter "passing scan"

**Ferramentas ASV Comuns**:

* Trustwave  
* Qualys  
* Rapid7

---

### **Passo 4.3: Auditoria (ROC) ou Completar SAQ** {#passo-4.3:-auditoria-(roc)-ou-completar-saq}

**Para ROC (Level 1\)**:

* QSA realiza entrevistas on-site  
* Testes de controles  
* Revisão de documentação  
* Geração do ROC (200-300 páginas)  
* Duração: 1-3 semanas on-site

**Para SAQ (Level 2-4)**:

* Preencher questionário  
* Coletar evidências  
* Executivo assina attestation  
* Submeter para adquirente

---

### **Passo 4.4: Submissão de AOC** {#passo-4.4:-submissão-de-aoc}

**Para quem submeter**:

* Adquirente/banco  
* Bandeiras (Visa, Mastercard) se Level 1  
* Parceiros comerciais (se solicitado)

**Validade**: 12 meses a partir da data de validação

---

## **Fase 5: Manutenção Contínua (Contínuo)** {#fase-5:-manutenção-contínua-(contínuo)}

**PCI-DSS não é "set and forget"** \- é um programa contínuo.

### **Tarefas Trimestrais:** {#tarefas-trimestrais:}

* ✅ Scan ASV de vulnerabilidades  
* ✅ Revisão de acessos e privilégios (ou semestral)  
* ✅ Revisão de firewall rulesets

### **Tarefas Anuais:** {#tarefas-anuais:}

* ✅ Renovação de certificação (SAQ ou ROC)  
* ✅ Testes de penetração (interno e externo)  
* ✅ Revisão de políticas  
* ✅ Treinamento de conscientização

### **Contínuo:** {#contínuo:}

* ✅ Patch management (30 dias para crítico)  
* ✅ Revisão diária de logs  
* ✅ Monitoramento de FIM

---

# **6\. Boas Práticas e Erros Comuns** {#6.-boas-práticas-e-erros-comuns}

## **Os 5 Maiores Erros que Causam Falhas na Auditoria** {#os-5-maiores-erros-que-causam-falhas-na-auditoria}

### **Erro \#1: Armazenar Dados Proibidos** {#erro-#1:-armazenar-dados-proibidos}

**O Problema**: Empresas armazenam CVV, trilha completa da tarja, ou PIN "por precaução" ou para "melhorar conversão".

**NUNCA FAÇA ISSO**. É proibição absoluta no PCI-DSS Requisito 3.2.

**Exemplo Real**:

sql

*\-- ❌ NUNCA FAZER ISSO*

CREATE TABLE transactions (

    id INT PRIMARY KEY,

    card\_number VARCHAR(16),

    cvv VARCHAR(4),          *\-- ❌ PROIBIDO*

    track\_data TEXT,         *\-- ❌ PROIBIDO se contiver dados completos da tarja*

    pin VARCHAR(16)          *\-- ❌ PROIBIDO*

);

\`\`\`

\*\*Consequência\*\*: Falha automática na auditoria \+ risco massivo de multas se descoberto pelas bandeiras.

\*\*Solução\*\*:

\- Deletar esses campos imediatamente

\- Usar tokenização \- gateway retém dados, você recebe token

\- Para billing recorrente, usar apenas PAN criptografado (sem CVV)

\---

\#\#\# Erro \#2: Escopo Incorreto do CDE

\*\*O Problema\*\*:

Empresas subestimam o escopo, deixando sistemas "fora" do CDE quando deveriam estar incluídos.

\*\*Cenário Real\*\*:

\`\`\`

Empresa afirma: "Apenas nosso servidor de pagamento está no CDE"

Realidade descoberta na auditoria:

\- Servidor de pagamento compartilha VLAN com servidores de produção

\- Admin panel no mesmo servidor

\- Backup server tem acesso sem firewall

→ TODO o data center entra no escopo

**Regra**: Se um sistema pode "alcançar" o CDE via rede SEM passar por firewall, **ele está no escopo**.

**Solução**:

* Segmentação rigorosa com firewalls  
* Testes de penetração validando segmentação (Req. 11.4.6)  
* Documentar claramente os limites do CDE

---

### **Erro \#3: Falta de Evidências** {#erro-#3:-falta-de-evidências}

**O Problema**: Controles estão implementados, mas sem documentação/evidência comprovável.

**Exemplos**:

* Firewall está configurado corretamente, mas sem documento de justificativas de regras  
* MFA implementado, mas sem lista de usuários com MFA ativado  
* Logs são revisados, mas sem registro de quem revisou e quando

**Princípio**: **"Se não está documentado, não existe"** na perspectiva de auditoria.

**Solução**:

* Criar templates de documentação para cada requisito  
* Manter logs de revisões (quem, quando, achados)  
* Screenshots, exports de configuração, políticas assinadas

---

### **Erro \#4: Subestimar Requisitos de Service Providers** {#erro-#4:-subestimar-requisitos-de-service-providers}

**O Problema**: Você terceiriza processamento para um gateway, mas não valida se ELE é PCI compliant.

**Requisito 12.8**: Manter inventário de service providers e garantir que eles são PCI-compliant.

**Cenário Real**:

* Empresa usa gateway XYZ para processar pagamentos  
* Assume que "eles devem ser compliant"  
* Na auditoria, QSA solicita AOC do gateway  
* Gateway não tem certificação válida  
* **Empresa falha na auditoria** por usar provider não-compliant

**Solução**:

* Exigir AOC de TODOS os service providers anualmente  
* Validar que AOC cobre os serviços que você usa  
* Inserir cláusulas contratuais sobre manter conformidade

---

### **Erro \#5: MFA Inadequado ou Mal Implementado** {#erro-#5:-mfa-inadequado-ou-mal-implementado}

**O Problema**: MFA implementado apenas para acesso VPN, mas não para:

* SSH dir

Continuar

8 de jan.

eto a servidores

* Acesso a banco de dados  
* Console de administração de cloud (AWS/Azure)

**Cenário Real na v4.0**:

Empresa tinha MFA para VPN ✅

Mas após conectar na VPN:

\- SSH para servidores sem MFA ❌

\- MySQL client sem MFA ❌

\- kubectl para Kubernetes sem MFA ❌

Req. 8.4.2 exige MFA para TODO acesso ao CDE, não apenas perímetro.

**Solução**:

* MFA em cada camada de acesso  
* SSH com certificados \+ OTP  
* AWS/Azure com MFA enforcement policies  
* Kubernetes com OIDC \+ MFA

---

## **Boas Práticas: Tokenização e P2PE** {#boas-práticas:-tokenização-e-p2pe}

### **Tokenização** {#tokenização}

**Quando Usar**: Praticamente sempre, especialmente e-commerce.

**Benefícios**:

* Reduz escopo de 329 requisitos para 22-169  
* Gateway assume responsabilidade pela segurança do PAN  
* Você armazena apenas tokens (não são dados regulados)

**Implementação**:

1. Integrar com Stripe, Adyen, PayPal, etc.  
2. Cliente insere dados DIRETO no gateway (não passam pelo seu servidor)  
3. Você recebe token de volta  
4. Armazena token para cobranças futuras  
5. Usa token para novas transações (gateway traduz para PAN)

**Exemplo \- Stripe Customer Objects**:

javascript

*// Frontend \- Criar token*

const {token} \= await stripe.createToken(cardElement);

*// Backend \- Criar customer com token*

const customer \= await stripe.customers.create({

  source: token.id,  *// Token descartável*

  email: 'cliente@exemplo.com'

});

*// Armazenar no seu DB*

db.query('INSERT INTO customers (stripe\_customer\_id) VALUES (?)', \[customer.id\]);

*// Cobranças futuras \- usando customer\_id (não precisa de PAN)*

await stripe.charges.create({

  amount: 5000,

  currency: 'brl',

  customer: customer.id  *// ✅ Usa referência, não PAN*

});

\`\`\`

\---

\#\#\# P2PE (Point-to-Point Encryption)

\*\*Quando Usar\*\*: Varejo físico com terminais POS.

\*\*Requisitos\*\*:

\- Usar apenas soluções \*\*PCI-validated P2PE\*\* (lista oficial no PCI SSC website)

\- Não pode ser "qualquer criptografia" \- precisa ser certificada

\*\*Benefícios\*\*:

\- PAN criptografado desde o swipe/chip no terminal

\- Descriptografado apenas pelo gateway (você nunca vê PAN em claro)

\- SAQ P2PE-HW com apenas 32 requisitos

\*\*Exemplo de Fornecedores P2PE Validados\*\*:

\- Ingenico AXIUM

\- Verifone VX Series com P2PE

\- CyberSource P2PE

\*\*Implementação\*\*:

\`\`\`

\[Cliente insere cartão\] → \[Terminal P2PE criptografa\] → \[Dados criptografados via internet\]

                                                               ↓

                                                    \[Gateway descriptografa e processa\]

                                                               ↓

                                                    \[Retorna aprovação/negação\]

                                                               ↓

                                              \[Você recebe apenas status \+ token\]

\`\`\`

\*\*Você nunca toca em PAN\*\* → Seu servidor de PDV está fora do escopo CDE.

\---

\#\# Criptografia Ponta-a-Ponta (E2EE) vs. P2PE

\*\*Confusão Comum\*\*: E2EE não é o mesmo que P2PE validado.

| Aspecto | E2EE Genérico | P2PE Validado PCI |

|---------|---------------|-------------------|

| Certificação | Não | Sim (PCI SSC) |

| Redução de Escopo | Limitada | Máxima |

| SAQ Aplicável | D (completo) | P2PE-HW (32 req.) |

| Custo | Baixo | Alto |

\*\*Regra\*\*: Se o fornecedor não está na \*\*lista oficial do PCI Council\*\*, não é P2PE validado e você não obtém redução de escopo.

\---

\# Conclusão e Próximos Passos

\#\# Checklist de Certificação

\`\`\`

Fase de Preparação:

☐ Mapeamento completo de fluxo de dados de cartão

☐ Definição clara do CDE

☐ Escolha do SAQ apropriado

☐ Gap analysis completado

Implementação Técnica:

☐ Tokenização ou P2PE implementado (se aplicável)

☐ TLS 1.2\+ em todos os endpoints

☐ MFA em TODO acesso ao CDE

☐ Senhas com 12\+ caracteres

☐ Firewall configurado e documentado

☐ Segmentação de rede validada

☐ FIM implementado

☐ Logs centralizados e retidos por 1 ano

☐ Antimalware em todos os sistemas

☐ Patch management automatizado

☐ Proteção contra e\-skimming (CSP \+ SRI \+ monitoring)

Documentação:

☐ Política de Segurança da Informação

☐ Network diagrams atualizados

☐ Inventário de sistemas

☐ Justificativas de regras de firewall

☐ Lista de service providers com AOCs

☐ Registros de treinamento

Validação:

☐ Scans ASV trimestrais passing

☐ Testes de penetração anuais

☐ ROC ou SAQ completado

☐ AOC assinado

☐ Submissão para adquirente/bandeiras

---

## **Recursos Adicionais** {#recursos-adicionais}

### **Documentação Oficial:** {#documentação-oficial:}

* **PCI SSC Website**: [https://www.pcisecuritystandards.org](https://www.pcisecuritystandards.org)  
* **PCI DSS v4.0 Full Standard**: [https://docs-prv.pcisecuritystandards.org/PCI%20DSS/Standard/PCI-DSS-v4\_0.pdf](https://docs-prv.pcisecuritystandards.org/PCI%20DSS/Standard/PCI-DSS-v4_0.pdf)  
* **SAQ Documents**: Disponíveis no portal PCI SSC  
* **ROC Reporting Template**: Para QSAs

### **Ferramentas:** {#ferramentas:}

* **ASV Scanners**: Trustwave, Qualys, Rapid7  
* **FIM**: OSSEC, Wazuh, Tripwire  
* **SIEM**: Splunk, ELK Stack, AWS CloudWatch  
* **Vulnerability Management**: Nessus, OpenVAS

### **Treinamento:** {#treinamento:}

* **QSA Certification**: Programa oficial do PCI SSC para auditores  
* **Internal Security Assessor (ISA)**: Certificação para assessores internos  
* **SANS Training**: Cursos especializados em PCI-DSS

---

## **Mensagem Final** {#mensagem-final}

**PCI-DSS não é apenas compliance \- é proteção real para seu negócio e seus clientes.**

A jornada para conformidade pode parecer intimidadora, mas seguindo este guia metodicamente:

1. **Reduza o escopo** sempre que possível (tokenização é seu melhor amigo)  
2. **Documente tudo** \- se não está documentado, não existe  
3. **Automatize** \- patch management, logs, FIM, scans  
4. **Treine sua equipe** \- segurança é responsabilidade de todos  
5. **Mantenha continuamente** \- PCI é um programa, não um projeto

**A conformidade é possível, e este guia fornece o roteiro completo para alcançá-la.**

Boa sorte na sua jornada PCI-DSS\! 🔒

---

**Versão do Guia**: 1.0  
 **Data**: Janeiro 2025  
 **Baseado em**: PCI-DSS v4.0 (vigente desde 31/03/2024)  
 **Autor**: Senior QSA Consultant

