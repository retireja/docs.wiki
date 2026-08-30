<span style="color: red; font-weight: bold;">Cópia Sigilosa: Proibida a divulgação e impressão deste documento.</span>

| **RETIREJÁ**<br>**PAINEL — GESTÃO DE CARDÁPIO** | |
| :--- | :--- |
| **Ator:** | <span style="color: blue;">Estabelecimento (Gestor) / Administrador</span> |
| **Referência:** | REF 005 |
| **Elaborado/revisado por** | Vitor Ferreira |
| **Data** | 27/08/2026 |
| **Aprovado por** | |
| **Data** | |

<br>

**1. INTRODUÇÃO**

O objetivo deste documento é estabelecer requisitos para o desenvolvimento do módulo **Gestão de Cardápio** do painel do estabelecimento.

Este módulo possui como finalidade permitir que cada estabelecimento da vila universitária mantenha, de forma autônoma, o catálogo de itens que oferece aos alunos, controlando preço, categoria, descrição e — principalmente — a disponibilidade imediata de cada item, que determina o que o aluno consegue pedir naquele momento.

A funcionalidade deve ser desenvolvida de forma eficiente, preconizando as boas práticas de desenvolvimento, experiência do usuário e layout seguindo os padrões estabelecidos no sistema.

<br>

**2. TECNOLOGIAS DE DESENVOLVIMENTO**

**Backend:** Laravel 13 (PHP 8.3) — `ProductController`, `ProductService`, middleware `restaurant.access`

**Frontend:** React 18 + Vite + TypeScript (`retireja-admin`), TanStack Query para cache e invalidação, shadcn/ui e TailwindCSS

<span style="color: red;">ATENÇÃO: o padrão institucional de requisitos prevê Frontend em Nuxt (Vue 3). A base implementada utiliza React 18 + Vite. Este documento descreve o sistema como ele existe.</span>

<span style="color: red; font-weight: bold;">ATENÇÃO — ISOLAMENTO MULTITENANT: toda rota de produto é aninhada sob `/restaurants/{restaurantId}` e protegida pelo middleware `restaurant.access`. O identificador do estabelecimento DEVE vir sempre do contexto de tenant ativo do painel, jamais de campo editável pelo usuário. O middleware permite acesso irrestrito ao papel `admin` e, ao papel `manager`, apenas aos restaurantes vinculados em `restaurant_user`; caso contrário responde HTTP 403.</span>

<span style="color: red;">ATENÇÃO — UI/UX: toda mutação bem-sucedida deve invalidar a consulta de produtos do estabelecimento ativo e emitir aviso de confirmação (toast). Nenhuma alteração pode depender de recarga manual da página.</span>

<span style="color: red;">ATENÇÃO: a exclusão de produto é operação DESTRUTIVA e irreversível, e propaga-se em cascata para os itens de pedidos históricos (`order_items.product_id` com `cascadeOnDelete`). Ver alerta no Caso de Uso 05.</span>

<br>

**3. TABELAS DO BANCO**

* `products` — `id (uuid, pk)`, `restaurant_id (fk, cascadeOnDelete)`, `name`, `description (text, null)`, `price (decimal 10,2)`, `category (128)`, `image_url (2048, null)`, `available (bool, default true)`, `timestamps`
* `restaurants` — estabelecimento proprietário do item
* `restaurant_user` — consultada pelo middleware para autorização do Gestor
* `order_items` — <span style="color: red;">impactada pela exclusão em cascata de produto</span>

<br>

**4. REQUISITOS FUNCIONAIS (CASOS DE USO)**

<span style="color: blue; font-weight: bold; font-size: 1.1em;">Caso de Uso 01: Consulta e Filtragem do Cardápio</span>

**Descrição**
* Listar todos os itens do estabelecimento ativo, com filtros de categoria e busca textual.

**Ações do Usuário**
* Visualizar a relação de produtos;
* Filtrar por categoria;
* Buscar produto pelo nome.

**Protótipo**
* Disponível em: Figma → Painel → Produtos

**Descrição da funcionalidade**

a) O usuário deve estar logado no sistema com o perfil de <span style="color: blue;">Estabelecimento (Gestor)</span> ou <span style="color: blue;">Administrador</span>, e ter acesso ao módulo;<br>
b) Na tela inicial do painel, o usuário deve acionar o item **Produtos** da barra lateral;<br>
c) Ao ser acionada, a tela deve requisitar `GET /api/restaurants/{restaurantId}/products`, utilizando o estabelecimento ativo do contexto de tenant;<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) Não havendo estabelecimento ativo, a consulta não deve ser disparada;<br>
d) O sistema deve exibir a tela de **Produtos** com os seguintes campos:<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) Título "Produtos" e resumo quantitativo;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) Durante o carregamento, deve exibir "Carregando…";<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2) Concluído o carregamento, deve exibir o total de itens e o total de itens ativos;<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii) Botão **Novo produto**;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) Deve permanecer desabilitado enquanto não houver estabelecimento ativo;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2) Ao ser acionado, deve abrir o formulário em modo de inclusão, conforme o Caso de Uso 02;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iii) Faixa de filtros por categoria;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) Deve conter a opção fixa **Todos**, seguida das categorias distintas efetivamente presentes no cardápio;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2) Categorias vazias devem ser desprezadas;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3) Ao ser acionada, deve filtrar a relação sem nova requisição ao servidor;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iv) Campo de busca com marcador "Buscar produto…";<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) Deve filtrar por correspondência parcial no nome, desconsiderando diferenças de caixa;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2) Deve operar de forma cumulativa ao filtro de categoria;<br>
&nbsp;&nbsp;&nbsp;&nbsp;v) Tabela de produtos, com as colunas Produto, Categoria, Preço, Disponível, Ativo e ações;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) O preço deve ser formatado no padrão brasileiro (R$ 0,00);<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2) Cada linha deve oferecer as ações de edição e exclusão;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3) Não havendo resultado, deve exibir "Nenhum produto encontrado.";<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4) Durante o carregamento, deve exibir indicador de progresso;<br>
&nbsp;&nbsp;&nbsp;&nbsp;vi) Bloco de erro;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) Falhando a requisição, deve exibir a mensagem devolvida pela API e o botão **Tentar novamente**;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2) Recebendo HTTP 403, deve exibir <span style="color: red;">"Acesso negado: você não tem permissão para este restaurante"</span>.

**Cenário BDD**
* **Dado** um gestor sem vínculo com o estabelecimento solicitado, **Quando** a listagem é requisitada, **Então** a API responde HTTP 403 e nenhum produto é exibido.

<br>

<span style="color: blue; font-weight: bold; font-size: 1.1em;">Caso de Uso 02: Cadastro de Novo Produto</span>

**Descrição**
* Incluir um novo item no cardápio do estabelecimento ativo.

**Ações do Usuário**
* Preencher os dados do produto;
* Definir a disponibilidade inicial;
* Salvar o cadastro.

**Protótipo**
* Disponível em: Figma → Painel → Produtos → Novo produto

**Descrição da funcionalidade**

a) O usuário deve acionar o botão **Novo produto** na tela de Produtos;<br>
b) O sistema deve exibir a janela de **Cadastro de Produto** com os seguintes campos:<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) Campo **Nome** — texto, obrigatório, máximo de 255 caracteres;<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii) Campo **Descrição** — texto livre, opcional;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iii) Campo **Preço (R$)** — numérico, obrigatório, valor mínimo 0;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) Deve aceitar duas casas decimais, compatível com `decimal(10,2)`;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iv) Campo **Categoria** — texto, opcional, máximo de 128 caracteres, com marcador "Opcional";<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) <span style="color: red;">O valor informado alimenta o filtro de categorias da listagem e a organização do cardápio no app do Aluno. Recomenda-se torná-lo obrigatório e padronizado por seleção, eliminando a inferência heurística descrita no documento REF 002.</span>;<br>
&nbsp;&nbsp;&nbsp;&nbsp;v) Interruptor **Disponível** — booleano, com valor inicial verdadeiro;<br>
&nbsp;&nbsp;&nbsp;&nbsp;vi) Botão **Cancelar**;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) Ao ser acionado, deve encerrar a janela descartando o preenchimento;<br>
&nbsp;&nbsp;&nbsp;&nbsp;vii) Botão **Salvar**;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) Ao ser acionado, o sistema deve submeter `POST /api/restaurants/{restaurantId}/products`;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2) Campos opcionais não preenchidos devem ser enviados como nulos;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3) Recebendo HTTP 201, o sistema deve:<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(a) Invalidar a consulta de produtos do estabelecimento ativo;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(b) Encerrar a janela e exibir aviso de confirmação;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4) Recebendo HTTP 422, deve exibir a primeira mensagem de erro devolvida, mantendo a janela aberta e o preenchimento intacto;<br>
c) O backend deve associar o produto ao `restaurantId` da rota, ignorando qualquer identificador de estabelecimento presente no corpo da requisição.

**Cenário BDD**
* **Dado** um preço negativo, **Quando** salvo o produto, **Então** recebo HTTP 422 e o item não é criado.

<br>

<span style="color: blue; font-weight: bold; font-size: 1.1em;">Caso de Uso 03: Alteração de Produto</span>

**Descrição**
* Editar os dados de um item já existente no cardápio.

**Ações do Usuário**
* Selecionar o produto;
* Alterar os dados desejados;
* Salvar as alterações.

**Protótipo**
* Disponível em: Figma → Painel → Produtos → Editar produto

**Descrição da funcionalidade**

a) O usuário deve acionar a ação de edição na linha do produto desejado;<br>
b) O sistema deve abrir a mesma janela do Caso de Uso 02, em modo de alteração, com todos os campos previamente preenchidos com os valores correntes;<br>
c) Ao ser acionado o botão **Salvar**, o sistema deve submeter `PUT /api/restaurants/{restaurantId}/products/{productId}`;<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) Devem ser enviados apenas os atributos efetivamente informados, permitindo alteração parcial;<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii) O backend deve validar cada atributo com as mesmas regras do cadastro, aplicando-as somente aos presentes;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iii) O backend deve confirmar que o produto pertence ao `restaurantId` da rota antes de alterar;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iv) Recebendo HTTP 200, o sistema deve invalidar a consulta de produtos, encerrar a janela e emitir aviso de confirmação;<br>
d) <span style="color: red;">ALERTA DE NEGÓCIO: a alteração de preço tem efeito imediato sobre novos pedidos. Como `order_items` não guarda o preço praticado, pedidos já registrados passam a ser reconstituídos com o preço novo. Ver pendência de modelagem no documento REF 003.</span>

**Cenário BDD**
* **Dado** que altero apenas o preço de um item, **Quando** salvo, **Então** nome, descrição e categoria permanecem inalterados na base.

<br>

<span style="color: blue; font-weight: bold; font-size: 1.1em;">Caso de Uso 04: Alternância Rápida de Disponibilidade</span>

**Descrição**
* Permitir que o estabelecimento retire ou devolva um item ao cardápio do aluno com um único acionamento, sem abrir formulário.

**Ações do Usuário**
* Acionar o interruptor de disponibilidade na linha do produto.

**Protótipo**
* Disponível em: Figma → Painel → Produtos → Coluna Ativo

**Descrição da funcionalidade**

a) Cada linha da tabela de produtos deve apresentar um interruptor refletindo o valor corrente de `available`;<br>
b) Ao ser acionado, o sistema deve submeter `PUT /api/restaurants/{restaurantId}/products/{productId}` contendo exclusivamente o atributo `available` invertido;<br>
c) Concluída a operação, o sistema deve:<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) Invalidar a consulta de produtos;<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii) Emitir aviso no formato "&lt;nome do produto&gt; ativado" ou "&lt;nome do produto&gt; desativado";<br>
&nbsp;&nbsp;&nbsp;&nbsp;iii) Atualizar o contador de itens ativos do cabeçalho;<br>
d) Um item marcado como indisponível:<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) Deve deixar de ser listado no cardápio do app do Aluno;<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii) Deve passar a ser recusado pela validação de criação de pedido, com HTTP 422;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iii) Deve permanecer visível e editável no painel;<br>
e) <span style="color: red;">RESTRIÇÃO CONHECIDA: o aviso de confirmação é emitido antes da resposta do servidor. Falhando a requisição, o usuário recebe confirmação indevida. O aviso deve ser deslocado para o retorno de sucesso da mutação.</span>

**Cenário BDD**
* **Dado** um item disponível na sacola de um aluno, **Quando** o estabelecimento o desativa e o aluno confirma o pedido, **Então** a API recusa a operação com HTTP 422.

<br>

<span style="color: blue; font-weight: bold; font-size: 1.1em;">Caso de Uso 05: Exclusão de Produto</span>

**Descrição**
* Remover definitivamente um item do cardápio do estabelecimento.

**Ações do Usuário**
* Acionar a exclusão na linha do produto;
* Confirmar a operação.

**Protótipo**
* Disponível em: Figma → Painel → Produtos → Excluir

**Descrição da funcionalidade**

a) O usuário deve acionar a ação de exclusão na linha do produto desejado;<br>
b) O sistema deve exibir caixa de diálogo de confirmação antes de qualquer chamada ao servidor;<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) A caixa deve identificar o produto pelo nome;<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii) A ação de confirmação deve receber tratamento visual destrutivo;<br>
c) Confirmada a operação, o sistema deve submeter `DELETE /api/restaurants/{restaurantId}/products/{productId}`;<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) O backend deve confirmar que o produto pertence ao `restaurantId` da rota;<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii) Concluída a exclusão, deve responder HTTP 204 sem corpo;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iii) O sistema deve invalidar a consulta de produtos e emitir aviso de confirmação;<br>
d) <span style="color: red; font-weight: bold;">ALERTA CRÍTICO: `order_items.product_id` possui restrição `cascadeOnDelete`. A exclusão de um produto APAGA os itens correspondentes de todos os pedidos históricos, corrompendo o histórico do aluno e qualquer apuração de faturamento ou de desperdício. Recomenda-se substituir a exclusão física por inativação lógica (`deleted_at` / `archived_at`), preservando o histórico. Enquanto a substituição não ocorrer, a exclusão deve ser restrita a produtos que nunca participaram de um pedido.</span>

**Cenário BDD**
* **Dado** um produto presente em pedidos concluídos, **Quando** o produto é excluído, **Então** os itens desses pedidos desaparecem da base — comportamento a ser corrigido.
