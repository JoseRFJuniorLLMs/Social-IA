# Arquitetura atual e proposta — Social-IA

**Status:** sistema feito — um dos 12 sistemas novos da plataforma (`plataforma/sistemas` do SIAFIC-IA), rota `/social` no painel único. Este repositório guarda só a documentação pública; o código fica no repositório da plataforma. Sem alegação de contratação ou validação formal com a Prefeitura.

**Pilha de verdade:** FastAPI, PostgreSQL (banco `prefeitura`, um esquema por sistema) e React com o visual do EscolaIA. Abre pelo painel único; a entrada única liga a conta da prefeitura aos sistemas sem trocar as contas, papéis e segundo fator de cada um.

1. **Identidade e acesso:** autenticação, perfis, permissões e trilha de acesso.
2. **Integração:** API Gateway, APIs versionadas e mensageria quando necessária.
3. **Processos:** workflow, prazos, notificações e documentos, quando aplicável ao domínio.
4. **Dados:** banco do domínio, catálogo de dados, retenção e cópias de segurança.
5. **Auditoria:** trilhas verificáveis e histórico de eventos; HeraclitusDB pode ser avaliado como componente de auditoria após validação de requisitos, desempenho, segurança e operação.
6. **IA:** serviços isolados, avaliação de qualidade, logs, proteção de dados e aprovação humana. apoio à organização documental e busca de informações, sem pontuar, classificar ou decidir automaticamente sobre pessoas ou famílias.
7. **Experiência:** portal web responsivo e interfaces móveis adequadas ao trabalho de campo e à conectividade disponível.

## Domínio

apoiar a gestão de atendimentos, serviços, programas e acompanhamentos socioassistenciais.

---

**BRASMASTER**
<!-- Rodapé institucional exigido em todos os sistemas. CNPJ e contato: a inserir após confirmação — não inventar. -->
