# Django Projeto: EventFlow Pro

Uma plataforma robusta de gestão inteligente de eventos, fornecedores, contratos, equipes e tarefas, voltada para assessorias/cerimonialistas.

A ideia é sair do comum: não será apenas um CRUD. Será um sistema com regras reais de negócio, autenticação, permissões, dashboards, API, filtros, relatórios, upload de arquivos e lógica operacional.

## 📋 Proposta do sistema

O EventFlow Pro permite que uma assessoria cadastre clientes, eventos, fornecedores, contratos, tarefas, pagamentos, equipe envolvida e cronogramas do evento.

## 🪄 Exemplo de uso:

Uma cliente contrata uma assessoria para organizar seu casamento. O sistema registra o evento, fornecedores, pagamentos, documentos, tarefas pendentes, equipe responsável e o cronograma do dia.

## 🌀 Módulos principais

### 1. Usuários e permissões

Você terá diferentes tipos de usuário:

- Administrador
- Assessor principal
- Membro da equipe
- Cliente
- Fornecedor

> Cada tipo verá telas diferentes.

**Exemplo**:

- Cliente vê apenas o próprio evento.
- Fornecedor vê apenas contratos e tarefas ligadas a ele.
- Equipe vê tarefas atribuídas.
- Administrador vê tudo.

### 2. Eventos

Cada evento terá:

- Nome do evento
- Tipo: casamento, aniversário, corporativo etc.
- Data e horário
- Local
- Cliente responsável
- Orçamento estimado
- Status: planejando, confirmado, em andamento, finalizado, cancelado

Aqui você pratica:

- CRUD completo
- Filtros
- Busca
- Status
- Relacionamentos
- Validações
- Permissões

### 3. Clientes

Cadastro de clientes com:

- Nome
- Telefone
- E-mail
- Endereço
- Observações
- Eventos vinculados

> Um cliente pode ter mais de um evento.

### 4. Fornecedores

Cadastro de fornecedores:

- Nome da empresa
- Categoria: buffet, decoração, fotografia, som, iluminação etc.
- Contato
- Avaliação interna
- Valor médio
- Documentos
- Status: ativo/inativo

Aqui você pode criar um recurso interessante:

> 🥇 Ranking de fornecedores mais usados e melhor avaliados.

### 5. Contratos

Cada evento poderá ter contratos com fornecedores.

Campos:

- Evento
- Fornecedor
- Valor contratado
- Data de assinatura
- Arquivo do contrato em PDF
- Status: pendente, assinado, cancelado
- Observações

Aqui você pratica:

- Upload de arquivos
- Relacionamento entre modelos
- Validação de valores
- Controle de status

### 6. Pagamentos

Controle financeiro do evento:

- Evento
- Fornecedor
- Valor
- Data de vencimento
- Data de pagamento
- Status: pendente, pago, atrasado
- Forma de pagamento

⚠️ **Regra de negócio**:

> Se a data de vencimento passou e não foi pago, o sistema marca como atrasado.

### 7. Tarefas

Sistema de tarefas para a equipe:

- Título
- Descrição
- Evento relacionado
- Responsável
- Prazo
- Prioridade: baixa, média, alta, urgente
- Status: pendente, em andamento, concluída

Aqui você pratica:

- Atribuição de usuários
- Filtros por status
- Filtros por responsável
- Validação de prazo
- Dashboard de produtividade

### 8. Cronograma do evento

Cada evento terá uma linha do tempo:

**Exemplo**:

```
15:00 — Entrada da equipe

16:00 — Decoração finalizada

18:00 — Chegada dos convidados

19:00 — Entrada dos noivos

21:00 — Jantar

23:00 — Encerramento
```

Campos:

- Evento
- Horário
- Atividade
- Responsável
- Observação

### 9. Dashboard

Crie uma página inicial com indicadores:

- Total de eventos ativos
- Eventos próximos
- Tarefas atrasadas
- Pagamentos pendentes
- Total previsto em contratos
- Fornecedores mais usados
- Eventos por status

### - 10. API REST

Depois do sistema web funcionando, crie uma API com Django REST Framework.

Endpoints sugeridos:

- /api/eventos/
- /api/clientes/
- /api/fornecedores/
- /api/tarefas/
- /api/pagamentos/

Aqui você pratica:

- Serializers
- ViewSets
- Routers
- Permissões de API
- Autenticação
- Filtros
- Técnicas que você vai praticar

Esse projeto permite treinar praticamente tudo que um desenvolvedor Django precisa:

- Models
- Views
- Templates
- Forms
- Class-Based Views
- Function-Based Views
- Autenticação
- Login/logout
- Permissões
- CRUD completo
- Relacionamentos ForeignKey
- Relacionamentos ManyToMany
- Upload de arquivos
- Validações
- Filtros
- Busca
- Paginação
- Mensagens com messages
- Dashboard
- API REST
- Organização em apps
- Testes automatizados
- Deploy
- Variáveis de ambiente
- Bootstrap
- Boas práticas de modularização
- Apps sugeridos

Estruture o projeto assim:
```
eventflow/
│
├── accounts/
├── clientes/
├── eventos/
├── fornecedores/
├── contratos/
├── financeiro/
├── tarefas/
├── dashboard/
├── api/
└── core/
```

## Desafio extra

Depois da versão principal, adicione:

- Notificações de tarefas atrasadas
- Exportação de relatório em PDF
- Envio de e-mail para cliente
- Histórico de alterações
- Sistema de comentários em tarefas
- Página pública para confirmação de presença
- QR Code para convidados
- Objetivo final


---

Fase 1 — Fundação do projeto

Comece pelo alicerce.

1. Criar ambiente
Venv/Conda
Instalar Django
Git
.gitignore
Requirements
2. Estrutura inicial

Crie:

core/
accounts/
eventos/
clientes/
fornecedores/
tarefas/
financeiro/

Não crie todos os apps possíveis agora. Vá evoluindo.

Fase 2 — Autenticação primeiro

Muita gente pula isso e sofre depois.

Faça:

Login
Logout
Controle de acesso
User customizado
Permissões básicas

Aprenda MUITO bem:

login_required
LoginRequiredMixin
PermissionRequiredMixin
Fase 3 — Modelagem

Antes de sair codando CRUD:

desenhe os relacionamentos.

Exemplo:

Cliente → possui vários eventos
Evento → possui várias tarefas
Evento → possui vários contratos
Contrato → pertence a um fornecedor

Isso evita retrabalho enorme depois.

Fase 4 — CRUD completo

Comece pelo núcleo:

Ordem recomendada:
Clientes
Eventos
Fornecedores
Tarefas
Financeiro
Fase 5 — Regras de negócio

Aqui o projeto começa a ficar “profissional”.

Exemplos:

impedir tarefa vencida sem responsável
impedir pagamento negativo
atualizar status automaticamente
impedir exclusão de evento finalizado
calcular atrasos

Isso diferencia um sistema real de um CRUD tutorial.

Fase 6 — Front-end

Use:

Bootstrap inicialmente
Navbar
Sidebar
Cards
Tabelas
Modais
Alerts

Depois evolua para:

HTMX
Alpine.js
AJAX
Fase 7 — Funcionalidades avançadas

Depois da base pronta:

Upload de arquivos
Dashboard
Gráficos
Busca
Paginação
Filtros
Exportação PDF
E-mails
API REST
Fase 8 — API REST

Quando o sistema web estiver sólido:

Django REST Framework
Serializers
JWT
ViewSets
Permissions
Fase 9 — Deploy

MUITA gente esquece isso.

Faça deploy real:

Railway
Render
VPS
Docker depois

Aprenda:

Gunicorn
WhiteNoise
PostgreSQL
Variáveis de ambiente
Estrutura profissional recomendada
eventflow/
│
├── apps/
│   ├── accounts/
│   ├── clientes/
│   ├── eventos/
│   ├── fornecedores/
│   ├── tarefas/
│   └── financeiro/
│
├── config/
│
├── templates/
├── static/
├── media/
├── requirements/
└── manage.py
Dica MUITO importante
Não tente fazer tudo perfeito.

O melhor caminho é:

Funciona → Organiza → Refatora → Melhora

e NÃO:

Planejar eternamente sem construir
O que esse projeto vai te ensinar na prática

Você vai encostar em:

arquitetura
organização
modelagem
autenticação
permissões
regras de negócio
banco de dados
front-end
API
deploy
manutenção
refatoração

Ou seja:

experiência muito próxima de um ambiente real.

Minha maior recomendação

Faça commits pequenos e constantes:

git commit -m "Cria autenticação base"
git commit -m "Implementa CRUD de clientes"
git commit -m "Adiciona validação de tarefas"

Isso vai ajudar MUITO no GitHub e no portfólio.

Outro ponto importante

Quando travar:

NÃO copie solução pronta inteira.

Tente:

entender o problema
pesquisar a documentação
testar hipóteses
depurar

É exatamente isso que desenvolvedores fazem diariamente.
