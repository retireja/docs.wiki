<span style="color: red; font-weight: bold;">Cópia Sigilosa: Proibida a divulgação e impressão deste documento.</span>

| **RETIREJÁ**<br>**CATÁLOGO E MONTAGEM DO PEDIDO** | |
| :--- | :--- |
| **Ator:** | <span style="color: blue;">Aluno UCSal (autenticado ou visitante)</span> |
| **Referência:** | REF 002 |
| **Elaborado/revisado por** | Vitor Ferreira |
| **Data** | 27/08/2026 |
| **Aprovado por** | |
| **Data** | |

<br>

**1. INTRODUÇÃO**

O objetivo deste documento é estabelecer requisitos para o desenvolvimento do módulo **Catálogo e Montagem do Pedido**.

Este módulo possui como finalidade permitir que o aluno da UCSal descubra os estabelecimentos da vila universitária, navegue pelos cardápios publicados, pesquise itens e monte sua sacola de compra até o momento do checkout, que é tratado no documento REF 003.

A funcionalidade deve ser desenvolvida de forma eficiente, preconizando as boas práticas de desenvolvimento, experiência do usuário e layout seguindo os padrões estabelecidos no sistema.

<br>

**2. TECNOLOGIAS DE DESENVOLVIMENTO**

**Backend:** Laravel 13 (PHP 8.3) — `RestaurantController`, `ProductController`, `RestaurantService`, `ProductService`

**Frontend:** React 18 + Vite + TypeScript (`retireja-frontend`), roteamento por `react-router-dom`, estado da sacola por Context API

<span style="color: red;">ATENÇÃO: o padrão institucional de requisitos prevê Frontend em Nuxt (Vue 3). A base implementada utiliza React 18 + Vite. Este documento descreve o sistema como ele existe.</span>

<span style="color: red;">ATENÇÃO — REGRA DE SACOLA ÚNICA: a sacola do RetireJá é de um único estabelecimento por vez. Ao adicionar um item de estabelecimento diferente do estabelecimento corrente, o sistema DEVE descartar o conteúdo anterior e iniciar nova sacola. Esta regra é condição para o cálculo de total e para a validação de horário de retirada no backend, que operam sempre sobre um único `restaurant_id`.</span>

<span style="color: red;">ATENÇÃO: o cardápio exibido ao aluno deve conter EXCLUSIVAMENTE produtos com `available = true`. A filtragem é aplicada no cliente (`useProducts`) e não deve substituir a validação de disponibilidade executada no backend no momento da criação do pedido.</span>

<span style="color: red;">ATENÇÃO — UI/UX: todas as telas do app do Aluno são mobile-first, com largura máxima de 480px e centralização horizontal. Valores monetários seguem o padrão brasileiro (R$ 0,00) em fonte monoespaçada.</span>

<br>

**3. TABELAS DO BANCO**

* `restaurants` — `id (uuid, pk)`, `name`, `open_hours (HH:MM-HH:MM)`, `address`, `phone`, `logo_url`, `timestamps`
* `products` — `id (uuid, pk)`, `restaurant_id (fk)`, `name`, `description`, `price (decimal 10,2)`, `category`, `image_url`, `available (bool)`, `timestamps`

A sacola NÃO é persistida em banco. É mantida no armazenamento local do navegador sob as chaves `rj_cart` (itens) e `rj_cart_restaurant` (estabelecimento corrente).

<br>

**4. REQUISITOS FUNCIONAIS (CASOS DE USO)**

<span style="color: blue; font-weight: bold; font-size: 1.1em;">Caso de Uso 01: Descoberta de Estabelecimentos (Home)</span>

**Descrição**
* Apresentar ao aluno os estabelecimentos disponíveis na vila universitária e servir de ponto de partida para todos os demais fluxos do aplicativo.

**Ações do Usuário**
* Visualizar a lista de estabelecimentos;
* Buscar estabelecimento pelo nome;
* Acessar um estabelecimento;
* Acessar a sacola corrente.

**Protótipo**
* Disponível em: Figma → App do Aluno → Home

**Descrição da funcionalidade**

a) O acesso à rota `/home` não exige autenticação; o aluno pode navegar como visitante;<br>
b) Ao ser acionada, a tela deve requisitar `GET /api/restaurants` e manter em cache local os estabelecimentos retornados, indexados por identificador;<br>
c) O sistema deve exibir a tela **Home** com os seguintes componentes:<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) Cabeçalho de localidade — rótulo "Vila Universitária" e ponto de retirada corrente;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) Ao ser acionado, deve redirecionar para a tela de Local de retirada (`/pickup-picker`);<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii) Saudação "O que vai pedir hoje?";<br>
&nbsp;&nbsp;&nbsp;&nbsp;iii) Campo de busca com marcador "Buscar restaurantes…";<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) Ao receber foco, deve redirecionar para a tela de Busca (`/search`);<br>
&nbsp;&nbsp;&nbsp;&nbsp;iv) Aviso de horário de pico — "Horário de pico · 12:00–14:00";<br>
&nbsp;&nbsp;&nbsp;&nbsp;v) Seção **Restaurantes** com a lista de estabelecimentos;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) Cada item deve apresentar nome do estabelecimento e faixa de funcionamento (`open_hours`);<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2) Ao ser acionado, deve navegar para `/restaurant/{restaurantId}`, transportando o nome do estabelecimento no estado da rota para evitar nova requisição;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3) Durante o carregamento, deve exibir esqueletos de conteúdo;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4) Falhando a requisição, deve exibir a mensagem <span style="color: red;">"Não foi possível carregar os restaurantes"</span> acompanhada do botão **Tentar novamente**;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(a) Ao ser acionado, o botão deve repetir a requisição sem recarregar a aplicação;<br>
&nbsp;&nbsp;&nbsp;&nbsp;vi) Barra de navegação inferior — itens Início, Pedidos e Perfil;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) O item Pedidos deve conduzir à sacola quando houver itens, e à lista de pedidos quando a sacola estiver vazia;<br>
&nbsp;&nbsp;&nbsp;&nbsp;vii) Botão flutuante **Ver sacola**;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) Deve ser exibido apenas quando a sacola possuir ao menos um item;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2) Deve apresentar a quantidade total de itens e o valor acumulado;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3) Deve permanecer oculto nas telas de sacola, pagamento, confirmação, login, cadastro e onboarding.

**Cenário BDD**
* **Dado** que a API está indisponível, **Quando** abro a Home, **Então** vejo a mensagem de erro e o botão de nova tentativa, sem tela em branco.

<br>

<span style="color: blue; font-weight: bold; font-size: 1.1em;">Caso de Uso 02: Busca de Itens</span>

**Descrição**
* Permitir a localização rápida de um item específico entre os cardápios já carregados na sessão.

**Ações do Usuário**
* Digitar o termo de busca;
* Selecionar um resultado;
* Reaproveitar buscas recentes.

**Protótipo**
* Disponível em: Figma → App do Aluno → Busca

**Descrição da funcionalidade**

a) O usuário deve acessar a rota `/search` a partir do campo de busca da Home;<br>
b) O sistema deve exibir a tela de **Busca** com os seguintes componentes:<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) Campo de entrada com marcador "Buscar itens…" e foco automático;<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii) Seção **Buscas recentes**;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iii) Seção **Em alta**;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iv) Lista de resultados;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) A busca deve incidir sobre o cache de produtos acumulado na sessão (`productsCache`), alimentado a cada visita a um cardápio;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2) A comparação deve desconsiderar diferenças de caixa;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3) Ao ser acionado um resultado, deve navegar para `/product/{restaurantId}/{productId}`;<br>
c) <span style="color: red;">RESTRIÇÃO CONHECIDA: por depender do cache de sessão, a busca não localiza itens de estabelecimentos ainda não visitados. A criação de um endpoint de busca global no backend deve ser avaliada.</span>

**Cenário BDD**
* **Dado** que ainda não abri nenhum cardápio, **Quando** pesquiso um item, **Então** a lista de resultados retorna vazia.

<br>

<span style="color: blue; font-weight: bold; font-size: 1.1em;">Caso de Uso 03: Consulta ao Cardápio do Estabelecimento</span>

**Descrição**
* Exibir os itens disponíveis de um estabelecimento, organizados por categoria.

**Ações do Usuário**
* Visualizar o cardápio;
* Filtrar por categoria;
* Selecionar um item;
* Retornar à tela anterior.

**Protótipo**
* Disponível em: Figma → App do Aluno → Cardápio

**Descrição da funcionalidade**

a) O usuário deve acessar a rota `/restaurant/{restaurantId}`, pública;<br>
b) Ao ser acionada, o sistema deve requisitar `GET /api/restaurants/{restaurantId}/products`;<br>
c) O sistema deve exibir a tela de **Cardápio** com os seguintes componentes:<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) Cabeçalho com o nome do estabelecimento e botão **Voltar**;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) Não havendo nome no estado da rota, deve exibir o título genérico "Cardápio";<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii) Faixa de categorias;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) Ao ser acionada uma categoria, deve filtrar a lista sem nova requisição;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iii) Lista de itens do cardápio;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) Cada item deve apresentar nome, descrição, preço formatado em Real e tempo estimado de preparo;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2) O sistema deve exibir somente itens com `available = true`;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3) Ao ser acionado um item, deve navegar para `/product/{restaurantId}/{productId}`;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4) Durante o carregamento, deve exibir a mensagem "Carregando cardápio…";<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5) Falhando a requisição, deve exibir <span style="color: red;">"Não foi possível carregar o cardápio"</span>;<br>
d) Concluído o carregamento, o sistema deve acrescentar os itens ao cache de produtos da sessão, disponibilizando-os para a Busca e para a tela de Detalhe;<br>
e) <span style="color: red;">Não havendo categoria cadastrada no produto, o sistema deve inferir a categoria a partir do nome do item por heurística de palavras-chave (`guessCategory`). Esta inferência é paliativa e deve ser substituída pelo campo `products.category`, já existente na base, quando o preenchimento pelo estabelecimento se tornar obrigatório.</span>

**Cenário BDD**
* **Dado** um cardápio com item indisponível, **Quando** acesso o estabelecimento, **Então** o item não é listado.

<br>

<span style="color: blue; font-weight: bold; font-size: 1.1em;">Caso de Uso 04: Detalhe do Item e Inclusão na Sacola</span>

**Descrição**
* Detalhar um item do cardápio e permitir a definição da quantidade desejada antes da inclusão na sacola.

**Ações do Usuário**
* Visualizar o detalhe do item;
* Ajustar a quantidade;
* Adicionar à sacola.

**Protótipo**
* Disponível em: Figma → App do Aluno → Detalhe do item

**Descrição da funcionalidade**

a) O usuário deve acessar a rota `/product/{restaurantId}/{productId}`, pública;<br>
b) O sistema deve localizar o item no cache de produtos da sessão;<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) Não sendo localizado, deve exibir <span style="color: red;">"Produto não encontrado."</span> e o botão **Voltar**;<br>
c) O sistema deve exibir a tela de **Detalhe do item** com os seguintes componentes:<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) Área visual do item;<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii) Nome, descrição e preço unitário;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iii) Seletor de quantidade;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) O valor mínimo deve ser 1;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2) Ao ser alterado, deve recalcular o subtotal exibido no botão de ação;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iv) Seção **Adicionais**;<br>
&nbsp;&nbsp;&nbsp;&nbsp;v) Botão **Adicionar à sacola**;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) Ao ser acionado, o sistema deve avaliar o estabelecimento corrente da sacola;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(a) Estando a sacola vazia ou pertencendo ao mesmo estabelecimento, deve somar a quantidade informada à quantidade já existente do item;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(b) Pertencendo a estabelecimento distinto, deve <span style="color: red;">descartar integralmente a sacola anterior</span> e iniciar nova sacola com o item selecionado;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(c) Deve registrar o identificador do estabelecimento corrente em `rj_cart_restaurant`;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(d) Deve persistir a sacola em `rj_cart` e retornar à tela anterior;<br>
d) <span style="color: red;">PENDÊNCIA DE UX: a substituição da sacola ocorre sem confirmação prévia do usuário. Recomenda-se caixa de diálogo de confirmação antes do descarte.</span>

**Cenário BDD**
* **Dado** que minha sacola contém itens do Estabelecimento A, **Quando** adiciono um item do Estabelecimento B, **Então** a sacola passa a conter apenas o item do Estabelecimento B.

<br>

<span style="color: blue; font-weight: bold; font-size: 1.1em;">Caso de Uso 05: Conferência e Ajuste da Sacola</span>

**Descrição**
* Permitir a revisão dos itens selecionados, o ajuste de quantidades e o encaminhamento ao checkout.

**Ações do Usuário**
* Visualizar os itens da sacola;
* Alterar quantidades;
* Remover itens;
* Limpar a sacola;
* Prosseguir para a confirmação do pedido.

**Protótipo**
* Disponível em: Figma → App do Aluno → Sacola

**Descrição da funcionalidade**

a) O usuário deve acessar a rota `/cart`, pública;<br>
b) Estando a sacola vazia, o sistema deve exibir:<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) Mensagem "Sua sacola está vazia";<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii) Botão **Explorar cardápio**, que redireciona para `/home`;<br>
c) Havendo itens, o sistema deve exibir a tela **Sua sacola** com os seguintes componentes:<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) Botão **Limpar**;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) Ao ser acionado, deve esvaziar a sacola e o estabelecimento corrente;<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii) Bloco **Retirar em** com o ponto de retirada e o tempo estimado;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iii) Lista de itens;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) Cada item deve apresentar nome, preço unitário e controle de quantidade;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2) Ao decrementar a quantidade para zero, o item deve ser removido da sacola;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3) Toda alteração deve ser persistida imediatamente em `rj_cart`;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iv) Bloco de totais;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) Linha **Subtotal** — somatório de preço unitário multiplicado pela quantidade;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2) Linha **Taxa de retirada** — valor fixo "Grátis";<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3) Linha **Total**;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(a) <span style="color: red;">O total exibido é meramente informativo. O valor devido é o total recalculado pelo backend a partir dos preços vigentes em `products` no instante da criação do pedido.</span>;<br>
&nbsp;&nbsp;&nbsp;&nbsp;v) Botão **Continuar**;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) Ao ser acionado, deve redirecionar para `/payment`, dando início ao fluxo descrito no documento REF 003.

**Cenário BDD**
* **Dado** um item com quantidade 1 na sacola, **Quando** aciono o decremento, **Então** o item é removido e o total é recalculado.
