# Modelo de dados conceitual — Social-IA

**Status:** sistema feito — um dos 12 sistemas novos da plataforma (`plataforma/sistemas` do SIAFIC-IA), rota `/social` no painel único. Este repositório guarda só a documentação pública; o código fica no repositório da plataforma. Sem alegação de contratação ou validação formal com a Prefeitura. Modelo conceitual inicial, sem esquema físico.

## Entidades candidatas (a validar)

Derivadas dos módulos do catálogo:

- registro de atendimentos e encaminhamentos;
- agenda e acompanhamento de famílias;
- gestão de serviços e programas;
- histórico de ações e planos de acompanhamento;
- relatórios gerenciais;
- controle de acesso por equipe e atribuição;

## Diretrizes

- Identificadores estáveis e histórico de alterações (auditoria).
- Dados pessoais minimizados, com base legal, retenção e controle de acesso (LGPD).
- Referências a outros sistemas por identificador e API, sem duplicar cadastros mestres.
- Estados e transições explícitos para processos com prazo ou decisão administrativa.
- Exportação em formatos abertos quando a informação for pública.

O detalhamento (entidades, atributos, relacionamentos, dicionário de dados) é etapa da validação de escopo, antes da implementação.

---

**BRASMASTER**
<!-- Rodapé institucional exigido em todos os sistemas. CNPJ e contato: a inserir após confirmação — não inventar. -->
