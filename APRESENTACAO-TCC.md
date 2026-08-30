# RetireJá — O que já foi construído

**Documento de alinhamento do grupo e do orientador**
Trabalho de Conclusão de Curso · Universidade Católica do Salvador
Última atualização: 30/08/2026

> **Como usar este documento**
> Ele foi escrito para que qualquer pessoa do grupo — e o orientador — consiga entender a aplicação inteira sem abrir o código: o que o sistema faz, como está dividido, quais regras já funcionam e o que ainda falta.

---

## Sumário

1. [O problema e a solução](#1-o-problema-e-a-solução)
2. [Como o sistema está dividido](#2-como-o-sistema-está-dividido)
3. [Tecnologias utilizadas](#3-tecnologias-utilizadas)
4. [O caminho do aluno, tela por tela](#4-o-caminho-do-aluno-tela-por-tela)
5. [O caminho do estabelecimento, tela por tela](#5-o-caminho-do-estabelecimento-tela-por-tela)
6. [O banco de dados](#6-o-banco-de-dados)
7. [As regras de negócio que já funcionam](#7-as-regras-de-negócio-que-já-funcionam)
8. [A API por dentro](#8-a-api-por-dentro)
9. [Quadro geral: pronto, parcial e não iniciado](#9-quadro-geral-pronto-parcial-e-não-iniciado)
10. [Como rodar o projeto na sua máquina](#10-como-rodar-o-projeto-na-sua-máquina)

---

## 1. O problema e a solução

### 1.1 O problema

Na vila universitária da UCSal, o intervalo entre aulas é curto e concentrado. Os estabelecimentos que servem lanches enfrentam uma fila que se forma toda de uma vez. O aluno gasta boa parte do intervalo esperando; o estabelecimento perde vendas porque não consegue atender o pico; e a produção feita "no chute" para dar conta da demanda gera desperdício.

### 1.2 A solução proposta

O **RetireJá** é uma plataforma de **pedido antecipado com retirada agendada**. O estabelecimento se cadastra e disponibiliza seu cardápio por um link. O aluno faz o pedido pelo celular durante a aula, escolhe o horário em que vai passar no balcão, paga pelo aplicativo e apenas retira. Sem fila, sem espera.

Sobre essa base, o TCC prevê dois diferenciais:

- **Recomendação por clusterização de perfis (IA)** — agrupar alunos com padrões de consumo semelhantes para sugerir lanches;
- **Mapeamento e análise de desperdícios** — usar o histórico de pedidos para ajudar o estabelecimento a produzir a quantidade certa.

> ⚠️ **Importante para o alinhamento do grupo:** esses dois módulos **ainda não têm nenhuma linha de código**. Não existem tabelas, rotas nem telas para eles. O que está construído hoje é toda a **base transacional** que os alimentará — ou seja, o registro confiável de quem pediu, o quê, quando e quanto. Sem essa base, nem a IA nem a análise de desperdício teriam dados para trabalhar. Ver a seção 9.

---

## 2. Como o sistema está dividido

O projeto são **três aplicações independentes** que conversam por uma API REST:

```mermaid
flowchart LR
    A["📱 retireja-frontend<br/>App do Aluno<br/>(React + Vite)"] -->|"HTTP + JWT"| C
    B["🖥️ retireja-admin<br/>Painel do Estabelecimento<br/>(React + Vite)"] -->|"HTTP + JWT"| C
    C["⚙️ retireja-api<br/>Backend<br/>(Laravel 13 / PHP 8.3)"] --> D[("🗄️ PostgreSQL")]
    A -.->|"login social"| E["🔑 Firebase Auth<br/>(Google)"]
    E -.->|"id_token verificado"| C
```

| Pasta | O que é | Quem usa |
| :--- | :--- | :--- |
| `retireja-api` | Backend. Concentra **todas** as regras de negócio, a autenticação e o banco. | — |
| `retireja-frontend` | Aplicativo do aluno. Interface mobile (largura máxima de 480px, feita para o celular). | Aluno UCSal |
| `retireja-admin` | Painel de gestão. Interface de desktop, pensada para ficar aberta no balcão. | Estabelecimento e Administrador |

**Por que separar em três?** Porque o aluno e o estabelecimento têm necessidades opostas. O aluno usa o celular, por poucos minutos, para uma tarefa. O balcão usa um monitor, o dia inteiro, acompanhando uma fila. Uma interface única atenderia mal aos dois. Já a API é uma só, o que garante que a regra de negócio seja **exatamente a mesma** independentemente de quem chama.

### 2.1 Os três perfis de usuário

| Perfil | Valor no banco | O que pode fazer |
| :--- | :--- | :--- |
| **Aluno** | `client` | Navegar no cardápio, fazer pedidos, acompanhar os próprios pedidos |
| **Estabelecimento (Gestor)** | `manager` | Operar o painel **apenas** dos estabelecimentos aos quais está vinculado |
| **Administrador** | `admin` | Tudo, em todos os estabelecimentos. Credencia novos estabelecimentos |

---

## 3. Tecnologias utilizadas

| Camada | Tecnologia | Por que foi escolhida |
| :--- | :--- | :--- |
| Backend | **Laravel 13** (PHP 8.3) | Framework maduro, com validação, ORM e migrations prontos. Reduz o tempo gasto em infraestrutura. |
| Banco | **PostgreSQL** | Suporte nativo a UUID e transações confiáveis, necessárias para o controle de concorrência dos pedidos. |
| Autenticação | **JWT** (`php-open-source-saver/jwt-auth`) | Token sem estado: a API não guarda sessão, o que facilita ter três clientes diferentes. |
| Login social | **Firebase Authentication** | Login com Google sem precisar implementar OAuth do zero. O backend valida o token recebido. |
| Frontend (ambos) | **React 18 + Vite + TypeScript** | TypeScript evita erros de tipo em tempo de escrita; Vite dá recarga instantânea no desenvolvimento. |
| Interface | **TailwindCSS + shadcn/ui** | Biblioteca de componentes acessíveis, sem prender o projeto a um visual pronto. |
| Dados no cliente | **TanStack Query** | Cuida de cache, recarga automática e estados de carregamento/erro. É o que mantém o painel atualizado sozinho. |

---

## 4. O caminho do aluno, tela por tela

Este é o fluxo completo, do primeiro acesso até a retirada no balcão.

```mermaid
flowchart TD
    A[Onboarding] --> B{Já tem conta?}
    B -->|Não| C[Criar conta]
    B -->|Sim| D[Entrar]
    B -->|Depois| E[Continuar como visitante]
    C --> F[Home: lista de estabelecimentos]
    D --> F
    E --> F
    F --> G[Cardápio do estabelecimento]
    G --> H[Detalhe do item]
    H --> I[Sacola]
    I --> J[Confirmar pedido:<br/>horário + PIX]
    J -->|visitante| D
    J --> K[Comprovante com<br/>número do pedido]
    K --> L[Meus pedidos:<br/>acompanhar status]
```

### 4.1 Entrada no aplicativo

O aluno é recebido por uma tela de apresentação com três caminhos: entrar, criar conta ou **continuar como visitante**.

A opção de visitante foi uma decisão de produto importante: o aluno consegue navegar por todo o cardápio sem se cadastrar. O login só é exigido no momento de confirmar o pedido — e, quando isso acontece, **a sacola é preservada** e o aluno volta exatamente para onde estava.

O login aceita **e-mail e senha** ou **conta Google**. No caso do Google, o aplicativo abre a janela do Firebase, recebe um token de identidade e envia esse token para a nossa API, que confere a assinatura junto ao Google antes de criar ou reconhecer o usuário. A senha nunca passa pelo nosso servidor nesse caminho.

### 4.2 Descoberta e cardápio

A Home lista os estabelecimentos da vila universitária com o respectivo horário de funcionamento. Ao entrar em um deles, o aluno vê o cardápio organizado por categoria.

**Detalhe relevante:** o cardápio mostra **somente** os itens que o estabelecimento marcou como disponíveis naquele momento. Se o balcão desativar um item porque acabou o estoque, ele some do aplicativo imediatamente — e, se algum aluno tiver esse item na sacola, a API recusa o pedido na confirmação.

### 4.3 Sacola

A sacola mostra os itens, permite ajustar quantidades e exibe subtotal, taxa de retirada (grátis) e total.

**Regra da sacola única:** a sacola do RetireJá pertence a **um estabelecimento por vez**. Se o aluno adicionar um item de outro estabelecimento, a sacola anterior é descartada e uma nova começa. Isso existe porque um pedido é sempre retirado em um único balcão, com um único horário de funcionamento a respeitar.

### 4.4 Confirmação e pagamento

Aqui o aluno escolhe daqui a quantos minutos vai passar no balcão — 15, 30, 45 ou 60 — e confirma. O método de pagamento é o PIX.

> ⚠️ **Ponto de atenção que precisa ser dito na apresentação:** o pagamento está **simulado**. Não há integração com banco ou provedor de pagamento; o serviço sempre responde "confirmado". Isso foi uma decisão consciente de escopo — a integração real com um PSP exige contrato, chave PIX e homologação, o que está fora do alcance do TCC. A arquitetura já está pronta para receber a integração: existe uma classe `PaymentService` isolada, e trocá-la por uma integração real não afeta o resto do sistema.

### 4.5 Comprovante e acompanhamento

Confirmado o pedido, o aluno recebe um número curto (formato `#RJ-A3F2`) para apresentar no balcão. Em "Meus pedidos", ele acompanha o andamento, separado entre **Em andamento** e **Histórico**.

> ⚠️ **Limitação conhecida:** a tela de pedidos do aluno **não se atualiza sozinha**. Não há notificação push nem WebSocket implementado. Hoje o aluno precisa reabrir a tela para ver que o pedido ficou pronto. Esse é um item de melhoria relevante e vale citá-lo como trabalho futuro.

---

## 5. O caminho do estabelecimento, tela por tela

O painel é a ferramenta de trabalho do balcão. Fica aberto no monitor durante todo o expediente.

### 5.1 Entrada e escolha do estabelecimento

O login do painel é separado do login do aluno. Um usuário com perfil de aluno que tente entrar aqui recebe acesso negado — e o contrário também vale.

Uma característica central: o painel é **multitenant**. Na mesma resposta do login, a API já devolve a lista de estabelecimentos que aquele usuário pode operar. Se forem dois ou mais, aparece um seletor no cabeçalho, e trocar de estabelecimento troca **todos** os dados da tela — produtos, pedidos e configurações.

### 5.2 Painel de pedidos — a tela principal

É um quadro Kanban com três colunas: **Aguardando**, **Preparando** e **Pronto**. Cada pedido é um cartão que o operador empurra para a etapa seguinte com um clique.

O que essa tela faz sozinha:

- **Busca pedidos novos a cada 10 segundos**, sem o operador precisar recarregar a página;
- **Recalcula o tempo de espera a cada 20 segundos**;
- **Marca pedidos urgentes em vermelho, com indicador pulsante** — um pedido aguardando aceite há mais de 3 minutos, ou em preparo há mais de 10 minutos;
- Exibe cinco indicadores no topo: quantos aguardando, preparando, prontos, entregues e o faturamento.

### 5.3 Gestão do cardápio

O estabelecimento cadastra, edita e exclui itens, e — o mais usado no dia a dia — **liga e desliga a disponibilidade** de cada item com um único clique. Acabou a coxinha às 11h? Um clique e ela some do aplicativo de todos os alunos.

### 5.4 Configurações

Dados cadastrais do estabelecimento: nome, endereço, telefone e horário de funcionamento.

> ⚠️ **Bug conhecido, já documentado:** o campo de horário está rotulado como "Instruções de retirada", mas grava direto no campo que a API exige no formato `HH:MM-HH:MM`. Se alguém digitar texto livre ali, **todos os pedidos daquele estabelecimento passam a ser recusados**. A correção está na lista de prioridades. Ver `wiki/PDS-007`.

---

## 6. O banco de dados

Cinco tabelas de negócio, todas com chave primária UUID (em vez de números sequenciais, o que evita expor o volume de pedidos da plataforma na URL).

```mermaid
erDiagram
    users ||--o{ orders : "faz"
    users }o--o{ restaurants : "gerencia (restaurant_user)"
    restaurants ||--o{ products : "oferece"
    restaurants ||--o{ orders : "recebe"
    orders ||--|{ order_items : "contém"
    products ||--o{ order_items : "é pedido em"

    users {
        uuid id PK
        string name
        string email UK
        string password
        string role "client, manager, admin"
    }
    restaurants {
        uuid id PK
        string name
        string open_hours "HH:MM-HH:MM"
        string address
        string phone
    }
    products {
        uuid id PK
        uuid restaurant_id FK
        string name
        decimal price
        string category
        boolean available
    }
    orders {
        uuid id PK
        uuid user_id FK
        uuid restaurant_id FK
        string status
        datetime pickup_time
        decimal total
        text notes
    }
    order_items {
        uuid id PK
        uuid order_id FK
        uuid product_id FK
        int quantity
        string notes
    }
```

A tabela `restaurant_user` é o que sustenta o multitenant: ela liga um gestor aos estabelecimentos que ele pode operar. Um gestor pode cuidar de dois pontos de venda; um estabelecimento pode ter vários funcionários com acesso.

---

## 7. As regras de negócio que já funcionam

Esta seção é a mais relevante para a defesa: mostra que o sistema **não é só tela**. Todas as regras abaixo estão implementadas no backend e são validadas em toda requisição, independentemente do que o frontend enviar.

### 7.1 Validação do horário de retirada

Quando o aluno confirma o pedido, a API verifica quatro coisas antes de aceitar:

| Regra | Valor | Por quê |
| :--- | :--- | :--- |
| Antecedência mínima | 15 minutos | O balcão precisa de tempo para produzir |
| Antecedência máxima | 7 dias | Evita pedidos absurdamente futuros que travariam a fila |
| Dentro do horário de funcionamento | Campo `open_hours` | Não adianta agendar retirada às 22h se o balcão fecha às 20h |
| Estabelecimento existe | Chave estrangeira | Integridade |

Se qualquer uma falhar, o pedido é recusado com HTTP 422 e uma mensagem específica. **Nada é gravado no banco.**

### 7.2 Máquina de estados do pedido

Um pedido não pode pular etapas nem voltar atrás. A API valida cada transição:

```mermaid
stateDiagram-v2
    [*] --> RECEIVED: aluno confirma o pedido
    RECEIVED --> PREPARING: balcão aceita
    PREPARING --> READY: balcão marca pronto
    READY --> FINISHED: aluno retira
    RECEIVED --> CANCELLED
    PREPARING --> CANCELLED
    READY --> CANCELLED
    FINISHED --> [*]
    CANCELLED --> [*]
```

Tentar concluir um pedido que ainda está aguardando, ou reabrir um pedido já finalizado, retorna erro. Isso protege contra dois operadores clicando ao mesmo tempo no mesmo pedido — a operação roda dentro de uma **transação com bloqueio do registro** (`lockForUpdate`).

O painel mostra rótulos em português (Aguardando, Preparando, Pronto, Entregue) e a API guarda os estados técnicos. A tradução entre os dois é feita em um único lugar do código, a classe `OrderPanelStatus`.

### 7.3 O valor do pedido nunca vem do cliente

O aplicativo mostra um total ao aluno, mas esse número é **apenas informativo**. Quando o pedido chega à API, o backend busca o preço vigente de cada produto no banco e recalcula tudo. Se alguém adulterar a requisição para enviar um total de R$ 0,01, o valor gravado será o correto.

### 7.4 Isolamento entre estabelecimentos

Toda rota do painel passa pelo middleware `restaurant.access`, que confere, a cada requisição:

- Se o usuário é `admin` → passa, qualquer estabelecimento;
- Se é `manager` → só passa se houver vínculo na tabela `restaurant_user`;
- Caso contrário → **HTTP 403**.

Ou seja: não basta o frontend "escolher" outro estabelecimento no seletor. Se não houver vínculo no banco, a API recusa.

### 7.5 Disponibilidade validada duas vezes

O cardápio já filtra itens indisponíveis, mas a API **valida de novo** no momento da criação do pedido. Isso cobre a corrida entre o aluno montar a sacola e o balcão desativar o item — o pedido é recusado em vez de gerar um item que não existe.

---

## 8. A API por dentro

Endpoints implementados, agrupados por permissão:

### 8.1 Públicos (sem autenticação)

| Método | Rota | O que faz |
| :--- | :--- | :--- |
| `POST` | `/api/auth/register` | Cadastro do aluno |
| `POST` | `/api/auth/login` | Login do aluno |
| `POST` | `/api/auth/google` | Login com conta Google |
| `POST` | `/api/login` | Login do painel (devolve token + estabelecimentos) |
| `GET` | `/api/restaurants` | Lista de estabelecimentos |
| `GET` | `/api/restaurants/{id}` | Dados de um estabelecimento |
| `GET` | `/api/restaurants/{id}/products` | Cardápio |

### 8.2 Autenticado — aluno

| Método | Rota | O que faz |
| :--- | :--- | :--- |
| `GET` | `/api/auth/me` | Dados do usuário logado |
| `POST` | `/api/auth/logout` | Encerra a sessão |
| `POST` | `/api/auth/refresh` | Renova o token |
| `POST` | `/api/orders` | Cria o pedido |
| `GET` | `/api/users/{id}/orders` | Pedidos do aluno |
| `POST` | `/api/orders/{id}/payment/confirm` | Confirma o pagamento (simulado) |

### 8.3 Autenticado — painel (com vínculo ao estabelecimento)

| Método | Rota | O que faz |
| :--- | :--- | :--- |
| `PUT` | `/api/restaurants/{id}` | Atualiza o estabelecimento |
| `POST` | `/api/restaurants/{id}/products` | Cadastra produto |
| `PUT` | `/api/restaurants/{id}/products/{pid}` | Edita produto |
| `DELETE` | `/api/restaurants/{id}/products/{pid}` | Exclui produto |
| `GET` | `/api/restaurants/{id}/orders` | Pedidos do estabelecimento |
| `PATCH` | `/api/restaurants/{id}/orders/{oid}/status` | Avança o pedido de etapa |

### 8.4 Autenticado — administrador

| Método | Rota | O que faz |
| :--- | :--- | :--- |
| `POST` | `/api/restaurants` | Credencia novo estabelecimento |
| `GET` | `/api/admin/orders` | Pedidos de todos os estabelecimentos |
| `PATCH` | `/api/admin/orders/{id}/status` | Altera o estado de qualquer pedido |

---

## 9. Quadro geral: pronto, parcial e não iniciado

Este quadro existe para evitar que alguém do grupo afirme na apresentação algo que o sistema não faz.

### 9.1 ✅ Implementado e funcionando

| Item | Onde |
| :--- | :--- |
| Cadastro e login do aluno (e-mail/senha) | App do aluno |
| Login com conta Google via Firebase | App do aluno |
| Login do painel, separado por perfil | Painel |
| Navegação como visitante, com sacola preservada no login | App do aluno |
| Listagem de estabelecimentos e cardápios | App do aluno |
| Sacola com regra de estabelecimento único | App do aluno |
| Criação de pedido com todas as validações | API |
| Máquina de estados do pedido, com bloqueio de concorrência | API |
| Acompanhamento de pedidos pelo aluno | App do aluno |
| Painel Kanban com atualização automática | Painel |
| Destaque de pedidos urgentes | Painel |
| Avanço de etapa do pedido | Painel |
| CRUD de produtos + liga/desliga de disponibilidade | Painel |
| Multitenant com isolamento validado no backend | API + Painel |
| Edição dos dados do estabelecimento | Painel |

### 9.2 🟡 Parcialmente implementado

| Item | O que falta |
| :--- | :--- |
| **Pagamento PIX** | Existe o fluxo e a tela, mas o serviço é simulado. Falta integração com PSP, QR Code e conciliação. |
| **Cancelamento de pedido** | O backend suporta integralmente; **não há botão** em nenhuma tela. |
| **Busca de itens no app** | Funciona, mas só pesquisa em cardápios já visitados na sessão. Falta um endpoint de busca global. |
| **Credenciamento de estabelecimento** | A rota da API existe; falta a tela no painel. |
| **Notificações** | Tela existe, mas com dados fixos. Não há evento, push nem e-mail. |
| **Configurações de notificação e grade semanal** | Os controles aparecem na tela mas não são salvos nem produzem efeito. |

### 9.3 🔴 Não iniciado

| Item | Observação |
| :--- | :--- |
| **Recomendação por clusterização (IA)** | Nenhuma tabela, rota ou tela. Diferencial acadêmico central — precisa de especificação. |
| **Mapeamento e análise de desperdícios** | Idem. |
| **Restrição a e-mail institucional UCSal** | Hoje qualquer e-mail é aceito no cadastro. |
| **Recuperação de senha** | A tabela existe no banco, sem rota que a utilize. |
| **Criação de usuário gestor pela interface** | Só via seeder ou banco direto. |
| **Atualização em tempo real para o aluno** | Sem WebSocket nem push. |

---

## 10. Como rodar o projeto na sua máquina

### 10.1 Pré-requisitos

- PHP 8.3 ou superior + Composer
- PostgreSQL
- Node.js 18+ (ou Bun)

### 10.2 Backend

```bash
cd retireja-api
composer install
cp .env.example .env
php artisan key:generate
php artisan jwt:secret
```

Edite o `.env` com os dados do seu PostgreSQL (`DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD`), crie o banco e rode:

```bash
php artisan migrate --seed
php artisan serve
```

A API sobe em `http://localhost:8000`.

### 10.3 App do aluno

```bash
cd retireja-frontend
npm install
cp .env.example .env
npm run dev
```

Sobe em `http://localhost:8080`. No `.env`, confirme `VITE_API_BASE_URL=http://localhost:8000/api`.

Para testar o login com Google, é preciso preencher as variáveis `VITE_FIREBASE_*` com os dados do console do Firebase. **Sem elas, o botão do Google simplesmente não aparece** e o login por e-mail/senha continua funcionando normalmente.

### 10.4 Painel

```bash
cd retireja-admin
npm install
cp .env.example .env
npm run dev -- --port 8081
```

> ⚠️ **Atenção:** os dois frontends estão configurados para a **porta 8080**. Rodando os dois ao mesmo tempo, um deles precisa usar outra porta — daí o `--port 8081` acima. Os endereços deste documento assumem o app do aluno em 8080 e o painel em 8081.

### 10.5 Usuários de teste (criados pelo `--seed`)

| Perfil | E-mail | Senha |
| :--- | :--- | :--- |
| Aluno | `client@example.com` | `password` |
| Administrador | `admin@example.com` | `password` |
| Gestor (2 estabelecimentos) | `manager@example.com` | `password` |

O seeder também cria dois estabelecimentos — **Restaurante Demo** (08:00-22:00) e **Cantina Sul** (10:00-20:00) — já vinculados ao gestor. É esse usuário que deve ser usado para demonstrar o multitenant.

> 💡 O seeder **não cria produtos**. Cadastre alguns pelo painel antes de demonstrar o fluxo do aluno, senão o cardápio aparecerá vazio.

