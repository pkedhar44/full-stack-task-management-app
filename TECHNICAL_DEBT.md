# Débito Técnico / Technical Debt

## Pendências de Infraestrutura

### 1. Automação de Database Migrations
**Status:** 🔴 Pendente  
**Prioridade:** Alta  
**Descrição:** Atualmente as migrations do Sequelize precisam ser executadas manualmente. Isso pode causar problemas em deploys futuros.

**Solução Recomendada:** Implementar container init no ECS Task Definition
- Container separado que roda `npx sequelize-cli db:migrate`
- Container principal depende do sucesso das migrations
- Logs isolados e rollback automático em caso de falha

**Alternativa:** Adicionar entrypoint script no Dockerfile que roda migrations antes de iniciar o servidor

**Impacto:** Médio - Funciona atualmente, mas requer intervenção manual em novos deploys

---

**Última atualização:** 2026-01-19
