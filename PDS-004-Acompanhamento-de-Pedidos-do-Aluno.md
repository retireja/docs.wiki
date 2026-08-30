<span style="color: red; font-weight: bold;">Cópia Sigilosa: Proibida a divulgação e impressão deste documento.</span>

| **RETIREJÁ**<br>**ACOMPANHAMENTO DE PEDIDOS DO ALUNO** | |
| :--- | :--- |
| **Ator:** | <span style="color: blue;">Aluno UCSal (autenticado)</span> |
| **Referência:** | REF 004 |
| **Elaborado/revisado por** | Vitor Ferreira |
| **Data** | 27/08/2026 |
| **Aprovado por** | |
| **Data** | |

<br>

**1. INTRODUÇÃO**

O objetivo deste documento é estabelecer requisitos para o desenvolvimento do módulo **Acompanhamento de Pedidos do Aluno**.

Este módulo possui como finalidade dar ao aluno visibilidade sobre a produção do seu pedido — do recebimento pelo estabelecimento até a liberação para retirada no balcão — bem como o acesso ao histórico de pedidos anteriores e à gestão da própria conta.

A funcionalidade deve ser desenvolvida de forma eficiente, preconizando as boas práticas de desenvolvimento, experiência do usuário e layout seguindo os padrões estabelecidos no sistema.

<br>

**2. TECNOLOGIAS DE DESENVOLVIMENTO**

**Backend:** Laravel 13 (PHP 8.3) — `OrderController@userOrders`, `OrderResource`, `OrderService`

**Frontend:** React 18 + Vite + TypeScript (`retireja-frontend`)

<span style="color: red;">ATENÇÃO: o padrão institucional de requisitos prevê Frontend em Nuxt (Vue 3). A base implementada utiliza React 18 + Vite. Este documento descreve o sistema como ele existe.</span>

<span style="color: red; font-weight: bold;">ATENÇÃO — SEM ATUALIZAÇÃO EM TEMPO REAL: a lista de pedidos do aluno é carregada uma única vez ao abrir a tela. Não existe polling, WebSocket, broadcast nem push. O aluno só percebe a mudança de status se recarregar a tela manualmente. A definição do mecanismo de notificação é requisito de negócio pendente e crítico para a proposta de valor do RetireJá.</span>

<span style="color: red;">ATENÇÃO: a consulta de pedidos exige o identificador do usuário na URL. O backend deve continuar validando que o solicitante é o próprio usuário ou um `admin`, independentemente do valor enviado pelo cliente.</span>

<br>

**3. TABELAS DO BANCO**

* `orders` — origem do status, horário de retirada e total
* `order_items` — itens do pedido, com `quantity` e `notes`
* `products` — nome e preço exibidos em cada item
* `restaurants` — nome do estabelecimento de retirada
* `users` — proprietário do pedido

Domínio de `orders.status` (enum `App\Enums\OrderStatus`):

| Valor | Significado para o aluno | Agrupamento na interface |
| :--- | :--- | :--- |
| `RECEIVED` | Pedido recebido, aguardando aceite | Em andamento |
| `PREPARING` | Em preparo | Em andamento |
| `READY` | Pronto para retirada | Em andamento |
| `FINISHED` | Retirado / concluído | Histórico |
| `CANCELLED` | Cancelado | Histórico |

<br>

**4. REQUISITOS FUNCIONAIS (CASOS DE USO)**

<span style="color: blue; font-weight: bold; font-size: 1.1em;">Caso de Uso 01: Consulta aos Meus Pedidos</span>

**Descrição**
* Listar os pedidos do aluno, separando os que estão em andamento daqueles já encerrados.

**Ações do Usuário**
* Visualizar os pedidos em andamento;
* Consultar o histórico;
* Recarregar a lista após falha.

**Protótipo**
* Disponível em: Figma → App do Aluno → Pedidos

**Descrição da funcionalidade**

a) O usuário deve estar logado no sistema com o perfil de <span style="color: blue;">Aluno UCSal</span>, e ter acesso ao módulo;<br>
b) Na tela inicial, o usuário deve acionar o item **Pedidos** da barra de navegação inferior;<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) Havendo itens na sacola, o item Pedidos conduz primeiro à sacola;<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii) Estando a sacola vazia, conduz diretamente à rota `/orders`;<br>
c) Ao ser acionada, a tela deve verificar a existência de token de sessão;<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) Não havendo token, deve encerrar o carregamento e exibir estado vazio, sem disparar requisição;<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii) Havendo token, deve carregar os estabelecimentos em cache e requisitar `GET /api/users/{userId}/orders`;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) O backend deve retornar os pedidos ordenados por `pickup_time` crescente;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2) O backend deve responder HTTP 403 quando o solicitante não for o proprietário nem `admin`;<br>
d) O sistema deve exibir a tela **Pedidos** com os seguintes componentes:<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) Cabeçalho com título "Pedidos" e botão **Voltar** para a Home;<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii) Alternador de abas;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) Aba **Em andamento** — deve listar pedidos cujo estado não seja concluído;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2) Aba **Histórico** — deve listar pedidos concluídos ou cancelados;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3) A aba **Em andamento** deve vir pré-selecionada;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iii) Indicador de carregamento durante a requisição;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iv) Bloco de erro;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) Falhando a requisição, deve exibir <span style="color: red;">"Não foi possível carregar os pedidos"</span> acompanhado do botão **Tentar novamente**;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2) Ao ser acionado, o botão deve repetir a requisição;<br>
&nbsp;&nbsp;&nbsp;&nbsp;v) Lista de pedidos;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) Cada cartão deve apresentar:<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(a) Número abreviado do pedido no formato `#RJ-XXXX`;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(b) Data e hora de retirada em linguagem relativa — "Hoje, HH:MM" quando dentro de 24 horas, "Ontem, HH:MM" quando dentro de 48 horas e a data abreviada nos demais casos;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(c) Quantidade total de itens;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(d) Valor total formatado em Real;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(e) Nome do estabelecimento de retirada;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(f) Selo de estado, conforme o Caso de Uso 02;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2) Não havendo pedidos na aba selecionada, deve exibir estado vazio;<br>
e) <span style="color: red;">RESTRIÇÃO CONHECIDA: os estados FINISHED e CANCELLED são apresentados ao aluno sob o mesmo rótulo de conclusão, impedindo que ele identifique um cancelamento. A diferenciação visual do cancelamento deve ser implementada.</span>

**Cenário BDD**
* **Dado** que possuo um pedido cancelado e um concluído, **Quando** abro a aba Histórico, **Então** ambos aparecem na lista.

<br>

<span style="color: blue; font-weight: bold; font-size: 1.1em;">Caso de Uso 02: Visualização do Estado de Produção do Pedido</span>

**Descrição**
* Comunicar ao aluno, de forma inequívoca, em que etapa da produção o pedido se encontra e quando ele pode ser retirado.

**Ações do Usuário**
* Identificar o estado do pedido;
* Identificar a previsão de retirada.

**Protótipo**
* Disponível em: Figma → App do Aluno → Pedidos → Cartão de pedido

**Descrição da funcionalidade**

a) O sistema deve traduzir o estado técnico do pedido para linguagem de negócio:<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) `READY` deve ser apresentado como **Retirar agora**, com destaque de cor de sucesso;<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii) `RECEIVED` e `PREPARING` devem ser apresentados como **Preparando**, com a estimativa de tempo;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iii) `FINISHED` e `CANCELLED` devem ser apresentados como **Concluído**;<br>
b) Estando o pedido pronto, o cartão deve exibir chamada de ação para retirada no balcão;<br>
c) O aluno não deve dispor de nenhuma ação capaz de alterar o estado do pedido;<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) A transição de estados é prerrogativa exclusiva do estabelecimento, conforme o documento REF 006;<br>
d) <span style="color: red;">PENDÊNCIA: não existe ação de cancelamento pelo aluno. Embora a API aceite a transição para CANCELLED a partir de RECEIVED, PREPARING ou READY, nenhuma rota está exposta ao perfil `client`. Deve-se definir se o aluno poderá cancelar e sob quais condições de prazo.</span>

**Cenário BDD**
* **Dado** um pedido no estado READY, **Quando** consulto meus pedidos, **Então** o cartão indica "Retirar agora" com destaque visual.

<br>

<span style="color: blue; font-weight: bold; font-size: 1.1em;">Caso de Uso 03: Central de Notificações</span>

**Descrição**
* Reunir em um único ponto os avisos relativos aos pedidos do aluno.

**Ações do Usuário**
* Consultar as notificações recebidas.

**Protótipo**
* Disponível em: Figma → App do Aluno → Notificações

**Descrição da funcionalidade**

a) O usuário deve acessar a rota `/notifications`;<br>
b) O sistema deve exibir a tela **Notificações** com a relação de avisos, cada qual contendo título, descrição e momento de ocorrência;<br>
c) <span style="color: red; font-weight: bold;">PENDÊNCIA CRÍTICA: a tela é hoje totalmente estática, alimentada por dados fixos na interface. Não existe tabela de notificações, emissão de evento no backend nem push. Para atender à proposta do RetireJá, devem ser especificados:</span><br>
&nbsp;&nbsp;&nbsp;&nbsp;i) Os eventos que geram notificação — no mínimo pedido aceito, pedido pronto e pedido cancelado;<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii) O canal de entrega — push do navegador, e-mail institucional ou ambos;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iii) A modelagem de persistência e o controle de leitura;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iv) O mecanismo de atualização da tela de pedidos em tempo real.

**Cenário BDD**
* **Dado** que meu pedido foi marcado como pronto pelo estabelecimento, **Quando** o evento ocorre, **Então** devo receber notificação — comportamento ainda não implementado.

<br>

<span style="color: blue; font-weight: bold; font-size: 1.1em;">Caso de Uso 04: Perfil do Aluno</span>

**Descrição**
* Apresentar os dados da conta do aluno e permitir o encerramento da sessão.

**Ações do Usuário**
* Consultar os próprios dados;
* Acessar as opções da conta;
* Encerrar a sessão.

**Protótipo**
* Disponível em: Figma → App do Aluno → Perfil

**Descrição da funcionalidade**

a) O usuário deve acessar a rota `/profile` pelo item **Perfil** da barra de navegação inferior;<br>
b) O sistema deve exibir a tela **Perfil** com os seguintes componentes:<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) Identificação do usuário — nome e e-mail da sessão corrente;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) Não havendo sessão, deve exibir chamada para entrar ou criar conta;<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii) Relação de opções da conta;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iii) Botão **Sair**;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) Ao ser acionado, o sistema deve executar o encerramento de sessão descrito no documento REF 001, Caso de Uso 05;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iv) Rodapé com a identificação de versão da aplicação;<br>
c) <span style="color: red;">PENDÊNCIA: a versão exibida no rodapé é um literal na interface e não acompanha o número de build. Deve passar a ser injetada em tempo de compilação.</span>

**Cenário BDD**
* **Dado** que aciono Sair no Perfil, **Quando** a operação conclui, **Então** sou conduzido ao Onboarding e nenhum dado de sessão permanece no navegador.
