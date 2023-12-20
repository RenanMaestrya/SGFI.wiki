# Documento de Requisitos

## 1. Introdução
### 1.1. Propósito do documento
Este documento propõe a especificação dos requisitos do Sistema de Gerenciamento da Fila de Impressão que será aplicado no setor de gráfica do IFRN.
### 1.2. Escopo do produto
O sistema tem como fundamento auxiliar e reduzir processos manuais durante as solicitações de impressão.
### 1.3. Visão geral do documento
Este documento apresenta uma visão geral do sistema, descrevendo suas funcionalidades e delimitações de requisitos, seja pelo contexto no qual será aplicado ou por questões de segurança.
## 2. Descrição Geral
O sistema irá auxiliar no fluxo de processos para solicitar e retirar impressões da gráfica. Onde a administração poderá receber solicitações dos professores e notificar dias para retiradas ou eventuais problemas.
## 2.1. Perspectiva do Produto
O sistema deve operar em uma máquina-servidor, onde a administração irá controlar os pedidos de impressão e enviar notificações automatizadas através de e-mail para os usuários.
## 2.2. Restrições Gerais
Para realizar acesso ao sistema os usuários poderão se autenticar através do SUAP, facilitando a usabilidade e permitindo com que façam solicitações à administração. Os administradores serão identificados e terão controle dos estados de cada solicitação.


# 3. Requisitos
## 3.1. Requisitos Funcionais

### [RF001 - Administrador(a) deve poder receber solicitações de impressão no sistema]
**Detalhes:**

- Informações da impressão: documento a ser impresso, quantidade de cópias e data de retirada;
Dados do professor: Nome e matrícula

**Responsável:**

Administrador(a)

**Importância:**

- [ X ] Obrigatório [  ] Importante  [  ] Desejável

### [RF002 - Administrador(a) deve poder marcar as solicitações como pendente, impresso ou retirado]
**Detalhes:**

- As solicitações serão categorizadas dentre esses três pontos para melhor organização

**Responsável:**

- Administrador(a)

**Importância:**

- [ X ] Obrigatório [  ] Importante  [  ] Desejável

### [RF003 - Administrador(a) deve poder notificar em alguns casos específicos ]
**Detalhes:**

- Deve poder notificar quando a impressão estiver pronta para retirada, quando houver problemas que impossibilitem o funcionamento geral e para demais avisos.

**Responsável:**

- Administrador(a)

**Importância:**

- [  ] Obrigatório [ X ] Importante  [  ] Desejável

## 3.1 Requisitos não Funcionais

### [RNF001 - Permitir que professores possam enviar mensagens de forma mais prática]

**Detalhes:**

- Através de um mecanismo de mensagem os professores poderiam fazer a solicitação de forma mais conveniente.

	
### [RNF002 - Permitir que o(a) administrador(a) receba as mensagens de forma mais organizada e concisa]

**Detalhes**

- As mensagens devem ser enfileiradas automaticamente de acordo com os requisitos da mesma, como data de retirada e prioridade do documento.

	
### [RNF003 - Deve existir um alerta visual quando se tratar de uma solicitação de prova]

**Detalhes**

- Sempre que for identificada uma solicitação de impressão de uma prova, o sistema deve alertar, de maneira visual, o mesmo.


