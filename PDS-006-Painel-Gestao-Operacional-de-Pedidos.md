<span style="color: red; font-weight: bold;">Cópia Sigilosa: Proibida a divulgação e impressão deste documento.</span>

| **RETIREJÁ**<br>**PAINEL — GESTÃO OPERACIONAL DE PEDIDOS** | |
| :--- | :--- |
| **Ator:** | <span style="color: blue;">Estabelecimento (Gestor) / Administrador</span> |
| **Referência:** | REF 006 |
| **Elaborado/revisado por** | Vitor Ferreira |
| **Data** | 27/08/2026 |
| **Aprovado por** | |
| **Data** | |

<br>

**1. INTRODUÇÃO**

O objetivo deste documento é estabelecer requisitos para o desenvolvimento do módulo **Gestão Operacional de Pedidos** do painel do estabelecimento.

Este módulo possui como finalidade ser a tela de trabalho do balcão durante o expediente: receber os pedidos feitos pelos alunos, sinalizar os que estão demorando, conduzir cada pedido pelo ciclo de produção — recebido, em preparo, pronto, entregue — e oferecer, em tempo de operação, os indicadores de fila e faturamento do dia.

A funcionalidade deve ser desenvolvida de forma eficiente, preconizando as boas práticas de desenvolvimento, experiência do usuário e layout seguindo os padrões estabelecidos no sistema.

<br>

**2. TECNOLOGIAS DE DESENVOLVIMENTO**

**Backend:** Laravel 13 (PHP 8.3) — `RestaurantOrderController`, `OrderService`, `OrderPanelStatus`, `AdminOrderResource`, middleware `restaurant.access`

**Frontend:** React 18 + Vite + TypeScript (`retireja-admin`), TanStack Query com `refetchInterval`

<span style="color: red;">ATENÇÃO: o padrão institucional de requisitos prevê Frontend em Nuxt (Vue 3). A base implementada utiliza React 18 + Vite. Este documento descreve o sistema como ele existe.</span>

<span style="color: red; font-weight: bold;">ATENÇÃO — TRADUÇÃO DE STATUS: o painel opera com rótulos próprios (`pending`, `preparing`, `ready`, `delivered`, `cancelled`), distintos dos estados canônicos da API (`RECEIVED`, `PREPARING`, `READY`, `FINISHED`, `CANCELLED`). A conversão é responsabilidade EXCLUSIVA da classe `App\Support\OrderPanelStatus`. Nenhum rótulo de painel pode ser gravado em `orders.status`, e nenhum estado canônico pode ser exibido ao operador.</span>

<span style="color: red;">ATENÇÃO — CONCORRÊNCIA: a transição de status deve ocorrer em transação com bloqueio pessimista (`lockForUpdate`) e revalidar tanto o vínculo do pedido com o estabelecimento quanto a legalidade da transição. Dois operadores do mesmo balcão podem acionar o mesmo pedido simultaneamente.</span>

<br>

**3. TABELAS DO BANCO**

* `orders` — `status`, `total`, `notes`, `created_at`, `pickup_time`
* `order_items` — itens do pedido, para composição do resumo exibido no cartão
* `products` — nome e preço unitário de cada item
* `users` — nome do aluno solicitante (`customer_name`)
* `restaurants` / `restaurant_user` — isolamento multitenant

Máquina de estados de `orders.status` — transições permitidas por `OrderService::assertStatusTransitionAllowed`:

| Estado atual | Transições permitidas |
| :--- | :--- |
| `RECEIVED` | `PREPARING`, `CANCELLED` |
| `PREPARING` | `READY`, `CANCELLED` |
| `READY` | `FINISHED`, `CANCELLED` |
| `FINISHED` | nenhuma (estado terminal) |
| `CANCELLED` | nenhuma (estado terminal) |

<br>

**4. REQUISITOS FUNCIONAIS (CASOS DE USO)**

<span style="color: blue; font-weight: bold; font-size: 1.1em;">Caso de Uso 01: Painel de Pedidos em Quadro Kanban</span>

**Descrição**
* Apresentar, em uma única tela de operação, todos os pedidos ativos do estabelecimento distribuídos pelas etapas de produção, com indicadores de fila e destaque para pedidos atrasados.

**Ações do Usuário**
* Acompanhar a fila de pedidos;
* Filtrar por etapa;
* Identificar pedidos urgentes;
* Avançar um pedido.

**Protótipo**
* Disponível em: Figma → Painel → Painel de pedidos

**Descrição da funcionalidade**

a) O usuário deve estar logado no sistema com o perfil de <span style="color: blue;">Estabelecimento (Gestor)</span> ou <span style="color: blue;">Administrador</span>, e ter acesso ao módulo;<br>
b) Na tela inicial, o usuário deve ser conduzido automaticamente ao Painel de pedidos, que é a rota raiz do painel;<br>
c) Ao ser acionada, a tela deve requisitar `GET /api/restaurants/{restaurantId}/orders`;<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) A consulta deve ser repetida automaticamente a cada 10 segundos, mantendo a fila atualizada sem intervenção do operador;<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii) O relógio interno da tela deve ser atualizado a cada 20 segundos, para recalcular tempos decorridos e urgências;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iii) O backend deve retornar os pedidos do estabelecimento ordenados por data de criação decrescente;<br>
d) O sistema deve exibir a tela **Painel de pedidos** com os seguintes campos:<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) Cabeçalho com o nome do estabelecimento ativo e a data corrente por extenso;<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii) Faixa de indicadores, composta por cinco cartões:<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) **Aguardando** — quantidade de pedidos em `pending`;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(a) Havendo pedidos urgentes, deve exibir o contador de urgências com indicador pulsante;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2) **Preparando** — quantidade de pedidos em `preparing`;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3) **Prontos** — quantidade de pedidos em `ready`;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4) **Entregues hoje** — quantidade de pedidos em `delivered`;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5) **Faturamento** — somatório do total de TODOS os pedidos retornados, formatado em Real;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(a) <span style="color: red;">RESTRIÇÃO CONHECIDA: o somatório inclui pedidos cancelados e não se limita ao dia corrente, apesar do rótulo. O cálculo deve passar a excluir `cancelled` e a filtrar por data, preferencialmente com apuração no backend.</span>;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iii) Faixa de filtros — **Todos**, **Aguardando**, **Preparando** e **Prontos**, cada qual com o respectivo contador;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) Ao ser acionado, deve restringir a exibição sem nova requisição ao servidor;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iv) Quadro Kanban com três colunas — Aguardando, Preparando e Pronto;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) Cada coluna deve exibir marcador de cor, rótulo e contador de pedidos;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2) Não havendo pedidos na coluna, deve exibir "Sem pedidos.";<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3) Pedidos em `delivered` e `cancelled` não devem figurar no quadro;<br>
&nbsp;&nbsp;&nbsp;&nbsp;v) Cartão de pedido, dentro de cada coluna, contendo:<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) Número abreviado do pedido — quatro últimos caracteres do identificador em caixa alta, precedidos de "#";<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2) Tempo decorrido desde a criação — "agora", "1 min" ou "N min";<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3) Nome do aluno solicitante;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4) Resumo dos itens no formato "quantidade × nome", limitado a duas linhas;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5) Bloco de observações, exibido apenas quando `orders.notes` estiver preenchido, com ícone de alerta;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6) Rodapé com a quantidade total de itens e o valor do pedido;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;7) Botão de avanço de etapa, conforme o Caso de Uso 03;<br>
e) <span style="color: red;">PENDÊNCIAS DE INTERFACE: o campo de busca do cabeçalho é decorativo e não filtra; o cartão de pedido possui manipulador de abertura de detalhe que não executa ação. Ambos devem ser implementados ou removidos.</span>

**Cenário BDD**
* **Dado** um pedido novo criado por um aluno, **Quando** decorrem até 10 segundos, **Então** o pedido aparece na coluna Aguardando sem que o operador recarregue a página.

<br>

<span style="color: blue; font-weight: bold; font-size: 1.1em;">Caso de Uso 02: Sinalização de Pedidos Urgentes</span>

**Descrição**
* Destacar visualmente os pedidos cujo tempo de permanência em uma etapa excede o limite operacional aceitável.

**Ações do Usuário**
* Identificar imediatamente os pedidos atrasados.

**Protótipo**
* Disponível em: Figma → Painel → Painel de pedidos → Cartão urgente

**Descrição da funcionalidade**

a) O sistema deve avaliar a urgência de cada pedido ativo a cada atualização do relógio interno;<br>
b) Um pedido deve ser considerado urgente quando:<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) Estiver em `pending` há 3 minutos ou mais desde a criação; ou<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii) Estiver em `preparing` há 10 minutos ou mais desde a criação;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iii) <span style="color: red;">RESTRIÇÃO CONHECIDA: ambos os limites são medidos a partir de `created_at`, e não do instante de entrada na etapa. Um pedido aceito rapidamente é marcado como urgente 10 minutos após a criação, ainda que esteja em preparo há poucos instantes. A modelagem de carimbos de transição (`accepted_at`, `ready_at`) resolve a distorção e é pré-requisito de qualquer métrica de tempo de produção.</span>;<br>
c) Sendo o pedido urgente, o sistema deve:<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) Aplicar borda e halo na cor de alerta ao cartão;<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii) Exibir indicador pulsante no canto superior do cartão;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iii) Apresentar o tempo decorrido na cor de alerta;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iv) Computá-lo no contador de urgências do cartão **Aguardando**;<br>
d) <span style="color: red;">PENDÊNCIA: não existe alerta sonoro nem notificação de sistema para pedido novo. A preferência "Som de alerta" já figura na tela de Configurações sem qualquer efeito. Ver documento REF 007.</span>

**Cenário BDD**
* **Dado** um pedido aguardando aceite há 4 minutos, **Quando** o painel recalcula as urgências, **Então** o cartão recebe destaque de alerta e o contador de urgentes é incrementado.

<br>

<span style="color: blue; font-weight: bold; font-size: 1.1em;">Caso de Uso 03: Avanço do Pedido no Ciclo de Produção</span>

**Descrição**
* Permitir que o operador conduza o pedido pela sequência de etapas, com um único acionamento por etapa.

**Ações do Usuário**
* Aceitar o pedido;
* Marcar o pedido como pronto;
* Concluir o pedido.

**Protótipo**
* Disponível em: Figma → Painel → Painel de pedidos → Ação do cartão

**Descrição da funcionalidade**

a) O cartão de pedido deve exibir um único botão de ação, determinado pela etapa corrente:<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) Estando em `pending`, o botão deve ser **Aceitar** e conduzir a `preparing`;<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii) Estando em `preparing`, o botão deve ser **Marcar pronto** e conduzir a `ready`;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iii) Estando em `ready`, o botão deve ser **Concluir** e conduzir a `delivered`;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iv) Estando em `delivered` ou `cancelled`, nenhum botão deve ser exibido;<br>
b) Ao ser acionado, o sistema deve submeter `PATCH /api/restaurants/{restaurantId}/orders/{orderId}/status` com o rótulo de destino;<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) O acionamento não deve propagar o evento ao cartão, evitando disparar a abertura do detalhe;<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii) O botão deve permanecer desabilitado enquanto a mutação estiver em curso;<br>
c) O backend deve processar a transição da seguinte forma:<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) Validar que o rótulo recebido pertence ao conjunto `pending`, `preparing`, `ready`, `delivered` ou `cancelled`;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) Rótulo desconhecido deve gerar HTTP 422 com <span style="color: red;">"Status inválido para o painel."</span>;<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii) Converter o rótulo para o estado canônico correspondente;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iii) Abrir transação e bloquear o pedido com `lockForUpdate`;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iv) Confirmar que o pedido pertence ao `restaurantId` da rota;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) Não pertencendo, deve responder HTTP 422 com <span style="color: red;">"O pedido não pertence a este restaurante."</span>;<br>
&nbsp;&nbsp;&nbsp;&nbsp;v) Validar a legalidade da transição segundo a máquina de estados da seção 3;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) Transição não permitida deve gerar HTTP 422 com "Cannot transition order status from X to Y.";<br>
&nbsp;&nbsp;&nbsp;&nbsp;vi) Gravar o novo estado e retornar o pedido atualizado no formato do painel;<br>
d) Recebida a resposta, o painel deve:<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) Invalidar a consulta de pedidos do estabelecimento ativo;<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii) Emitir aviso "Status atualizado";<br>
&nbsp;&nbsp;&nbsp;&nbsp;iii) Falhando a operação, emitir aviso destrutivo contendo a mensagem devolvida pela API;<br>
e) <span style="color: red;">O avanço de etapa é a ÚNICA forma de o aluno tomar conhecimento do andamento do pedido. Enquanto o mecanismo de notificação descrito no documento REF 004 não existir, o operador deve ser orientado a chamar o aluno pelo número do pedido no balcão.</span>

**Cenário BDD**
* **Dado** um pedido já concluído, **Quando** uma segunda requisição tenta concluí-lo novamente, **Então** a API responde HTTP 422 e o estado permanece `FINISHED`.

<br>

<span style="color: blue; font-weight: bold; font-size: 1.1em;">Caso de Uso 04: Acompanhamento do Fluxo de Status</span>

**Descrição**
* Oferecer ao gestor uma visão consolidada do ciclo de status e da relação de pedidos em andamento, em formato de lista densa.

**Ações do Usuário**
* Consultar a distribuição dos pedidos por etapa;
* Consultar a lista de pedidos ativos;
* Avançar um pedido a partir da lista.

**Protótipo**
* Disponível em: Figma → Painel → Fluxo de status

**Descrição da funcionalidade**

a) O usuário deve acionar o item **Pedidos** da barra lateral, acessando a rota `/orders` do painel;<br>
b) A tela deve utilizar a mesma consulta do Painel de pedidos, compartilhando cache e atualização periódica;<br>
c) O sistema deve exibir a tela **Fluxo de status** com os seguintes campos:<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) Bloco **Ciclo de status**;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) Deve apresentar as quatro etapas — Aguardando, Preparando, Pronto e Entregue — encadeadas por indicadores de sequência;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2) Cada etapa deve exibir rótulo, descrição e contador de pedidos;<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii) Tabela **Em andamento**;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) Deve listar os pedidos que não estejam em `delivered` nem em `cancelled`;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2) Cada linha deve apresentar número abreviado, nome do aluno, resumo dos itens, tempo decorrido, selo de estado e botão de avanço;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3) Pedidos urgentes devem ter o tempo decorrido apresentado na cor de alerta, seguido de marcador de exclamação;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4) Não havendo pedidos ativos, deve exibir "Nenhum pedido ativo no momento.";<br>
&nbsp;&nbsp;&nbsp;&nbsp;iii) Bloco de erro com botão **Tentar novamente**, nos mesmos moldes das demais telas do painel.

**Cenário BDD**
* **Dado** que avanço um pedido pela tela de Fluxo de status, **Quando** retorno ao Painel de pedidos, **Então** o pedido já figura na coluna correspondente à nova etapa.

<br>

<span style="color: blue; font-weight: bold; font-size: 1.1em;">Caso de Uso 05: Cancelamento de Pedido</span>

**Descrição**
* Permitir que o estabelecimento cancele um pedido que não poderá ser produzido.

**Ações do Usuário**
* Acionar o cancelamento;
* Justificar o motivo;
* Confirmar a operação.

**Protótipo**
* Disponível em: Figma → Painel → Painel de pedidos → Cancelar pedido

**Descrição da funcionalidade**

a) O backend já suporta integralmente a operação:<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) O rótulo `cancelled` é aceito por `PATCH /api/restaurants/{restaurantId}/orders/{orderId}/status`;<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii) A transição é permitida a partir de `RECEIVED`, `PREPARING` ou `READY`;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iii) A partir de `FINISHED` ou `CANCELLED`, deve responder HTTP 422 com <span style="color: red;">"Não é possível cancelar um pedido no estado X."</span>;<br>
b) <span style="color: red; font-weight: bold;">PENDÊNCIA DE INTERFACE: nenhuma tela do painel expõe a ação de cancelamento. O estado `cancelled` só é alcançável por chamada direta à API. A ação deve ser implementada nos cartões do Kanban e nas linhas da tabela de Fluxo de status.</span>;<br>
c) Ao ser implementada, a funcionalidade deve observar os seguintes requisitos:<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) Exigir confirmação explícita, com tratamento visual destrutivo;<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii) Exigir o registro do motivo do cancelamento;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) O motivo deve ser persistido em coluna própria de `orders`, e não em `notes`, que pertence ao aluno;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iii) Notificar o aluno, conforme o mecanismo a ser definido no documento REF 004;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iv) <span style="color: red;">Definir a regra de estorno do pagamento, indissociável da integração PIX pendente no documento REF 003;</span><br>
&nbsp;&nbsp;&nbsp;&nbsp;v) Excluir o pedido cancelado do somatório de faturamento.

**Cenário BDD**
* **Dado** um pedido em preparo que não pode ser produzido, **Quando** o operador o cancela informando o motivo, **Então** o pedido assume o estado `CANCELLED`, sai do quadro Kanban e o aluno é notificado — comportamento a implementar.
