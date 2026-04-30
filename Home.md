# Network Monitoring SaaS - Documentation

Bem-vindo à documentação do **Network Monitoring SaaS**! 🚀

Um sistema SaaS inteligente para monitoramento de redes, com descoberta automática de dispositivos, coleta de métricas, análise de tráfego, geolocalização, detecção de anomalias e visualização operacional em dashboard.

---

## 📋 Índice de Conteúdo

### Começando
- [[Getting Started]] - Guia de instalação e primeiros passos
- [[Architecture]] - Visão geral da arquitetura do sistema
- [[Components]] - Componentes principais do projeto

### Desenvolvimento
- [[Development Setup]] - Configuração do ambiente de desenvolvimento
- [[Dashboard Web]] - Guia de desenvolvimento do dashboard Angular
- [[Services]] - Documentação dos microsserviços

### Operação
- [[Deployment]] - Guia de deployment em produção
- [[Monitoring & Logging]] - Monitoramento e logs do sistema
- [[Troubleshooting]] - Resolução de problemas comuns

### Referência
- [[API Documentation]] - Documentação das APIs
- [[Database Schema]] - Esquema do banco de dados
- [[ADRs]] - Arquitetura e Decisões Arquiteturais

---

## 🎯 Visão Geral

O sistema opera em um ciclo contínuo:

```
descobrir → coletar → analisar → enriquecer → alertar → visualizar → repetir
```

### Objetivo

Fornecer visibilidade clara e contínua da rede, respondendo perguntas críticas:

- ✅ Quais dispositivos estão conectados à rede?
- ✅ Quem consome mais banda?
- ✅ Para onde o tráfego está indo?
- ✅ Existem anomalias ou comportamentos suspeitos?
- ✅ A rede está saudável?
- ✅ Quais eventos precisam de ação imediata?

---

## 🏗️ Arquitetura em Alto Nível

```
Dashboard → Monitor de Recursos → [Descoberta | Tráfego | Geo | Anomalias] → Banco de Dados
```

**Componentes principais:**

| Componente | Responsabilidade |
|-----------|-----------------|
| **SaaS Dashboard** | Interface do cliente, visualização de dados e relatórios |
| **Monitor de Recursos** | Orquestração central de todas as operações |
| **Descoberta e Inventário** | Identificação de dispositivos da rede |
| **Coleta de Tráfego** | Métricas de banda, latência, perda de pacotes |
| **Geolocalização** | Enriquecimento com contexto geográfico |
| **Anomalias e Insights** | Detecção de comportamentos incomuns |
| **Multi Tenancy** | Isolamento de dados entre clientes |

---

## ✨ Principais Funcionalidades

- 🔍 Descoberta automática de dispositivos
- 📊 Dashboard em tempo quase real
- 🌍 Geolocalização de origem e destino
- 🚨 Sistema de alertas e anomalias
- 📈 Gráficos e análise de tráfego
- 🔐 Controle de acesso e isolamento por cliente

---

## 🛠️ Stack Tecnológico

- **Frontend**: Angular 21.2 + TypeScript
- **Backend**: Node.js + Express + TypeScript
- **Workspace**: Monorepo (Workspaces npm)
- **Apps**: `apps/` (dashboard-web)
- **Serviços**: `services/` (ai-anomaly-service e outros)

---

## 🚀 Próximos Passos

1. **Começar a desenvolver**: [[Getting Started]]
2. **Entender a arquitetura**: [[Architecture]]
3. **Setup local**: [[Development Setup]]
4. **Deploy**: [[Deployment]]

---

## 📞 Suporte

**Última atualização**: 2026-04-30

## Como usar esta página:

1. Acesse: https://github.com/GiovaniRodrigo/network-monitoring-saas/wiki/_new
2. **Title**: coloque `Home`
3. **Body**: copie o conteúdo markdown acima
4. Clique em **Save Page**