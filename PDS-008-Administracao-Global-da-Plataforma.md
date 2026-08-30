<span style="color: red; font-weight: bold;">Cópia Sigilosa: Proibida a divulgação e impressão deste documento.</span>

| **RETIREJÁ**<br>**ADMINISTRAÇÃO GLOBAL DA PLATAFORMA** | |
| :--- | :--- |
| **Ator:** | <span style="color: blue;">Administrador da Plataforma</span> |
| **Referência:** | REF 008 |
| **Elaborado/revisado por** | Vitor Ferreira |
| **Data** | 27/08/2026 |
| **Aprovado por** | |
| **Data** | |

<br>

**1. INTRODUÇÃO**

O objetivo deste documento é estabelecer requisitos para o desenvolvimento do módulo **Administração Global da Plataforma**.

Este módulo possui como finalidade dar ao Administrador do RetireJá os instrumentos de governança da plataforma: o credenciamento dos estabelecimentos da vila universitária, a criação e o vínculo dos usuários que operarão cada painel e a supervisão transversal dos pedidos de todos os estabelecimentos.

A funcionalidade deve ser desenvolvida de forma eficiente, preconizando as boas práticas de desenvolvimento, experiência do usuário e layout seguindo os padrões estabelecidos no sistema.

<br>

**2. TECNOLOGIAS DE DESENVOLVIMENTO**

**Backend:** Laravel 13 (PHP 8.3) — `AdminUserController`, `RestaurantController@store`, `OrderAdminController`, middleware `admin`

**Frontend:** React 18 + Vite + TypeScript (`retireja-admin`)

<span style="color: red;">ATENÇÃO: o padrão institucional de requisitos prevê Frontend em Nuxt (Vue 3). A base implementada utiliza React 18 + Vite. Este documento descreve o sistema como ele existe.</span>

<span style="color: red; font-weight: bold;">ATENÇÃO — FALHA DE SEGURANÇA CONHECIDA: a rota `POST /api/auth/register-panel-admin` é PÚBLICA. Qualquer pessoa com acesso à API pode criar um usuário com papel `admin`, obtendo controle irrestrito sobre todos os estabelecimentos, cardápios e pedidos da plataforma. A tela correspondente do painel (`/admin/user`) é igualmente pública e anuncia explicitamente que não exige sessão. Esta rota DEVE ser protegida antes de qualquer publicação em ambiente produtivo.</span>

<span style="color: red;">ATENÇÃO: as rotas administrativas são protegidas pelo par de middlewares `auth:api` e `admin`. O middleware `admin` deve recusar, com HTTP 403, qualquer usuário cujo papel não seja `admin` — inclusive o papel `manager`.</span>

<br>

**3. TABELAS DO BANCO**

* `users` — criação de usuários com papel `admin`
* `restaurants` — credenciamento dos estabelecimentos
* `restaurant_user` — vínculo entre Gestor e estabelecimento
* `orders` / `order_items` — supervisão transversal de pedidos

<br>

**4. REQUISITOS FUNCIONAIS (CASOS DE USO)**

<span style="color: blue; font-weight: bold; font-size: 1.1em;">Caso de Uso 01: Criação de Usuário Administrador do Painel</span>

**Descrição**
* Criar uma conta com papel `admin`, habilitada a operar o painel de qualquer estabelecimento e as rotas administrativas da plataforma.

**Ações do Usuário**
* Informar nome, e-mail, senha e confirmação;
* Submeter o cadastro.

**Protótipo**
* Disponível em: Figma → Painel → Criar administrador

**Descrição da funcionalidade**

a) O usuário deve acessar a rota `/admin/user` ou `/admin/users` do painel;<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) <span style="color: red; font-weight: bold;">A tela é hoje pública e não exige sessão. A restrição de acesso ao perfil `admin` é requisito obrigatório de correção.</span>;<br>
b) O sistema deve exibir a tela **Criar administrador** com os seguintes campos:<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) Campo **Nome** — texto, obrigatório, máximo de 255 caracteres;<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii) Campo **E-mail** — texto, obrigatório, formato de e-mail válido, único em `users`;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iii) Campo **Senha** — sigiloso, obrigatório, aderente à política padrão do Laravel;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iv) Campo **Confirmar senha** — sigiloso, obrigatório, idêntico ao campo Senha;<br>
&nbsp;&nbsp;&nbsp;&nbsp;v) Botão de submissão;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) Ao ser acionado, o sistema deve submeter `POST /api/auth/register-panel-admin`;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2) O backend deve criar o registro com `role = admin`, ignorando qualquer papel enviado pelo cliente;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3) Recebendo HTTP 201, o sistema deve emitir o aviso "Conta criada — use seu e-mail e senha na tela de login";<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4) Recebendo HTTP 422, deve exibir a primeira mensagem de erro devolvida;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5) A resposta NÃO deve conter token; o usuário criado deve autenticar-se pela tela de login;<br>
c) O usuário criado por este caso de uso obtém, imediatamente:<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) Acesso ao painel de TODOS os estabelecimentos cadastrados;<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii) Permissão de leitura e alteração de cardápio e pedidos de qualquer estabelecimento;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iii) Acesso às rotas administrativas da plataforma.

**Cenário BDD**
* **Dado** um e-mail já utilizado por um aluno, **Quando** submeto a criação de administrador, **Então** recebo HTTP 422 e nenhum usuário é criado nem tem seu papel alterado.

<br>

<span style="color: blue; font-weight: bold; font-size: 1.1em;">Caso de Uso 02: Credenciamento de Estabelecimento</span>

**Descrição**
* Cadastrar um novo estabelecimento da vila universitária na plataforma, tornando-o visível aos alunos.

**Ações do Usuário**
* Informar os dados do estabelecimento;
* Definir a janela de funcionamento;
* Confirmar o credenciamento.

**Protótipo**
* Disponível em: Figma → Painel → Estabelecimentos → Novo estabelecimento

**Descrição da funcionalidade**

a) O usuário deve estar logado no sistema com o perfil de <span style="color: blue;">Administrador da Plataforma</span>, e ter acesso ao módulo;<br>
b) A operação deve ser submetida a `POST /api/restaurants`, protegida por `auth:api` e `admin`;<br>
c) O backend deve validar os seguintes atributos:<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) `name` — obrigatório, texto, máximo de 255 caracteres;<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii) `open_hours` ou `opening_hours` — texto, máximo de 255 caracteres;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) Ao menos um dos dois deve ser informado e não vazio;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2) Não sendo informado nenhum, deve responder HTTP 422 com <span style="color: red;">"Informe open_hours ou opening_hours."</span>;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3) <span style="color: red;">O valor DEVE respeitar a máscara `HH:MM-HH:MM`. A validação da máscara ainda não é aplicada na gravação, apenas na criação de pedido — ver documento REF 007.</span>;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iii) `address` — opcional, texto, máximo de 500 caracteres;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iv) `phone` — opcional, texto, máximo de 32 caracteres;<br>
&nbsp;&nbsp;&nbsp;&nbsp;v) `logo_url` — opcional, texto, máximo de 2048 caracteres;<br>
d) Aprovada a validação, o sistema deve criar o registro e responder HTTP 201 com o estabelecimento criado;<br>
e) Criado o estabelecimento, ele passa imediatamente a figurar em `GET /api/restaurants`, e portanto na Home do app do Aluno;<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) <span style="color: red;">ALERTA: não existe atributo de publicação ou de estabelecimento ativo. Um estabelecimento recém-credenciado, ainda sem cardápio cadastrado, já aparece ao aluno com cardápio vazio. Recomenda-se a criação da coluna `published` ou `active` em `restaurants`.</span>;<br>
f) <span style="color: red; font-weight: bold;">PENDÊNCIA DE INTERFACE: nenhuma tela do painel expõe o credenciamento de estabelecimento. A operação só é possível por chamada direta à API. A tela de gestão de estabelecimentos é requisito pendente.</span>

**Cenário BDD**
* **Dado** um usuário com papel `manager`, **Quando** tenta credenciar um estabelecimento, **Então** a API responde HTTP 403 e nada é criado.

<br>

<span style="color: blue; font-weight: bold; font-size: 1.1em;">Caso de Uso 03: Vínculo de Gestor a Estabelecimento</span>

**Descrição**
* Associar um usuário com papel `manager` a um ou mais estabelecimentos, delimitando o alcance do seu painel.

**Ações do Usuário**
* Selecionar o usuário;
* Selecionar os estabelecimentos;
* Confirmar o vínculo.

**Protótipo**
* Disponível em: Figma → Painel → Estabelecimentos → Gestores

**Descrição da funcionalidade**

a) O vínculo é registrado na tabela `restaurant_user`, com chave primária composta por `user_id` e `restaurant_id`;<br>
b) O vínculo governa integralmente o alcance do Gestor:<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) Determina a lista de estabelecimentos devolvida no login do painel, conforme o documento REF 001;<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii) Determina a autorização concedida pelo middleware `restaurant.access` em cada requisição;<br>
c) <span style="color: red; font-weight: bold;">PENDÊNCIA CRÍTICA: não existe rota de API nem tela para criação de usuário com papel `manager`, tampouco para a gravação do vínculo. Hoje, o vínculo só é produzido pelo seeder de desenvolvimento (`DatabaseSeeder`, que cria o usuário `manager@example.com` associado a dois estabelecimentos) ou por manipulação direta do banco de dados. Nenhum dos dois caminhos é utilizável em produção — este é o principal bloqueio à operação real da plataforma.</span>;<br>
d) A funcionalidade a ser desenvolvida deve contemplar:<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) Criação de usuário com papel `manager`, restrita ao Administrador;<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii) Vínculo e desvínculo de estabelecimentos, com seleção múltipla;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iii) Consulta dos gestores vinculados a cada estabelecimento;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iv) Fluxo de definição de senha inicial pelo próprio gestor, dependente do fluxo de recuperação de senha pendente no documento REF 001;<br>
&nbsp;&nbsp;&nbsp;&nbsp;v) Registro de auditoria das concessões e revogações de acesso.

**Cenário BDD**
* **Dado** um gestor cujo vínculo com um estabelecimento foi revogado, **Quando** ele requisita os pedidos daquele estabelecimento, **Então** a API responde HTTP 403.

<br>

<span style="color: blue; font-weight: bold; font-size: 1.1em;">Caso de Uso 04: Supervisão Transversal de Pedidos</span>

**Descrição**
* Permitir ao Administrador consultar e intervir nos pedidos de todos os estabelecimentos da plataforma.

**Ações do Usuário**
* Consultar todos os pedidos;
* Alterar o estado de um pedido.

**Protótipo**
* Disponível em: Figma → Painel → Supervisão

**Descrição da funcionalidade**

a) O usuário deve estar logado no sistema com o perfil de <span style="color: blue;">Administrador da Plataforma</span>, e ter acesso ao módulo;<br>
b) O endpoint `GET /api/admin/orders` deve retornar os pedidos de TODOS os estabelecimentos;<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) Deve ordenar por `pickup_time` crescente;<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii) Deve retornar os pedidos no formato canônico, com estados `RECEIVED`, `PREPARING`, `READY`, `FINISHED` e `CANCELLED`;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iii) <span style="color: red;">RESTRIÇÃO CONHECIDA: a consulta não possui paginação nem filtro por período ou estabelecimento. O volume tende a inviabilizar a resposta à medida que a base cresce. A paginação é requisito obrigatório.</span>;<br>
c) O endpoint `PATCH /api/admin/orders/{orderId}/status` deve permitir a alteração de estado de qualquer pedido;<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) O atributo `status` deve ser informado no formato canônico, e não no rótulo do painel;<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii) A operação deve respeitar a mesma máquina de estados descrita no documento REF 006;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iii) A operação deve ocorrer em transação com bloqueio pessimista do pedido;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iv) A alteração dispensa a verificação de vínculo com estabelecimento, por se tratar de perfil global;<br>
d) O Administrador dispõe adicionalmente da permissão de:<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) Consultar os pedidos de qualquer aluno por `GET /api/users/{userId}/orders`;<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii) Confirmar o pagamento de qualquer pedido por `POST /api/orders/{orderId}/payment/confirm`;<br>
e) <span style="color: red;">PENDÊNCIA DE INTERFACE: nenhuma tela do painel consome as rotas administrativas. O Administrador opera hoje pela mesma interface do Gestor, alternando o estabelecimento ativo no seletor do cabeçalho. Uma tela de supervisão transversal é requisito pendente.</span>;<br>
f) <span style="color: red;">PENDÊNCIA DE AUDITORIA: intervenções administrativas sobre pedidos de terceiros não são registradas. Devem passar a ser, com identificação do autor, do pedido, do estado anterior e do instante da alteração.</span>

**Cenário BDD**
* **Dado** um pedido em `PREPARING` de um estabelecimento qualquer, **Quando** o Administrador o promove a `READY`, **Então** a alteração é aceita e passa a refletir-se no painel daquele estabelecimento.

<br>

**5. AÇÕES CORRETIVAS PRIORITÁRIAS**

<span style="color: red; font-weight: bold;">Prioridade máxima — bloqueiam a publicação da plataforma:</span>

a) Proteger `POST /api/auth/register-panel-admin` e a tela `/admin/user`, restringindo ambas ao perfil `admin` autenticado;<br>
b) Implementar a criação de usuário com papel `manager` e a gravação do vínculo em `restaurant_user`;<br>
c) Implementar rota protegida no painel, impedindo o acesso às telas sem sessão válida;<br>
d) Corrigir a divergência do campo de horário descrita no documento REF 007, Caso de Uso 02;<br>
e) Substituir a exclusão física de produto por inativação lógica, conforme o documento REF 005, Caso de Uso 05.
