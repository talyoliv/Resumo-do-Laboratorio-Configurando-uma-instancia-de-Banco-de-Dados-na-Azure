# 📌 Resumo do Laboratório – Configurando uma Instância de Banco de Dados na Azure

Este repositório contém o resumo do laboratório **Microsoft Azure – Configurando uma instância de Banco de Dados** da DIO.

---

## 🖥 Criação do Servidor

Antes de criar o banco de dados, é necessário configurar um **servidor** na Azure, que servirá como ambiente hospedeiro.  
Esse servidor define:
- Nome e região de hospedagem
- Administrador e credenciais de acesso
- Configuração inicial de rede e segurança

---

### 🔹 Tipos de Banco de Dados Disponíveis
- **SQL Server** (em várias edições)
- **Azure SQL Database (PaaS)**
- **PostgreSQL** (Flexible ou Single Server)
- **MySQL**
- **MariaDB**
- **Cosmos DB**

💡 A escolha do tipo e versão do banco impacta:
- Funcionalidades disponíveis
- Compatibilidade com aplicações existentes
- Custo final

---

## 💾 Backup

A Azure oferece diferentes **tipos de backup**:

- **LRS – Locally Redundant Storage**  
  Replicação dentro do mesmo datacenter.
- **ZRS – Zone-Redundant Storage**  
  Replicação entre zonas na mesma região.
- **GRS – Geo-Redundant Storage**  
  Replicação para outra região, ideal para recuperação de desastres.

⏳ Retenção configurável conforme necessidade do negócio.

---

## 🌐 Rede Virtual e Endereçamento

- Configuração de **VNet** e sub-redes para isolamento.
- Definição de regras de **firewall** e endereçamento IP.
- Escolha entre **acesso público** (com restrição de IP) ou **acesso privado**.
- Possibilidade de habilitar **proteção avançada contra ameaças**.
- **Desligamento automático** opcional para ambientes de teste.

---

## 🛡 Monitoramento e Gerenciamento

- **Azure Monitor** e **Log Analytics** para métricas e logs.
- **Monitoramento de integridade** para prever falhas.
- **Alertas configuráveis** para incidentes críticos.
- **Escalabilidade automática** para variação de carga.

---

## 🗄 Banco de Dados SQL e Ambiente de Carga

- Escolher **nível de desempenho** com base na carga esperada.
- Simular **carga de trabalho** antes da implantação final.
- Ajustar **índices e parâmetros** para otimizar desempenho.

---

## 📊 SLA – Disponibilidade

| SLA      | Tipo de Backup/Redundância           | Cenário de Uso                                           |
|----------|--------------------------------------|----------------------------------------------------------|
| 99,9%    | LRS – Locally Redundant Storage      | Baixo custo, dados não críticos                          |
| 99,95%   | ZRS – Zone-Redundant Storage         | Alta disponibilidade na mesma região                     |
| 99,99%   | GRS – Geo-Redundant Storage          | Serviços críticos com recuperação de desastre regional   |

---

## 💰 Custo Estimado Mensal

O custo depende de:
- Tipo e versão do banco
- Recursos de CPU, memória e armazenamento
- Tipo de backup e redundância
- Tráfego de rede

🔹 **Ferramenta útil:** [Calculadora de Preços da Azure](https://azure.microsoft.com/pt-br/pricing/calculator/)

---

## 📝 Resumo Final

Configurar uma instância de banco de dados na Azure envolve:
1. Criar o **servidor** com região, credenciais e rede.
2. Escolher o **tipo e versão** do banco.
3. Definir recursos e redundância conforme SLA desejado.
4. Configurar backup e monitoramento.
5. Prever custos usando a calculadora da Azure.

