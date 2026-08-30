<span style="color: red; font-weight: bold;">Cópia Sigilosa: Proibida a divulgação e impressão deste documento.</span>

| **RETIREJÁ**<br>**AUTENTICAÇÃO E CONTROLE DE ACESSO** | |
| :--- | :--- |
| **Ator:** | <span style="color: blue;">Aluno UCSal / Administrador / Estabelecimento (Gestor)</span> |
| **Referência:** | REF 001 |
| **Elaborado/revisado por** | Vitor Ferreira |
| **Data** | 27/08/2026 |
| **Aprovado por** | |
| **Data** | |

<br>

**1. INTRODUÇÃO**

O objetivo deste documento é estabelecer requisitos para o desenvolvimento do módulo **Autenticação e Controle de Acesso**.

Este módulo possui como finalidade identificar de forma inequívoca cada usuário do RetireJá, separando o acesso das duas aplicações da plataforma — o aplicativo do Aluno e o painel do Estabelecimento — e garantindo que as operações de cardápio, pedido e faturamento sejam sempre executadas por um perfil autorizado e vinculado ao estabelecimento correto.

A funcionalidade deve ser desenvolvida de forma eficiente, preconizando as boas práticas de desenvolvimento, experiência do usuário e layout seguindo os padrões estabelecidos no sistema.

<br>

**2. TECNOLOGIAS DE DESENVOLVIMENTO**

**Backend:** Laravel 13 (PHP 8.3) · JWT via `php-open-source-saver/jwt-auth` · guard `api`

**Frontend:** React 18 + Vite + TypeScript (`retireja-frontend` e `retireja-admin`), TailwindCSS e shadcn/ui

**Identidade federada:** Firebase Authentication (provedor Google) no app do Aluno; verificação do `id_token` no backend via `firebase/php-jwt`

<span style="color: red;">ATENÇÃO: o padrão institucional de requisitos prevê Frontend em Nuxt (Vue 3). A base implementada utiliza React 18 + Vite. Este documento descreve o sistema como ele existe; qualquer migração de stack deve gerar revisão formal deste PDS.</span>

<span style="color: red;">ATENÇÃO: a senha NUNCA deve trafegar ou ser persistida em texto puro. O hash é responsabilidade do cast `hashed` no model `User`. O token JWT do Aluno é gravado em `localStorage` sob a chave `retireja_access_token` e o do Painel sob `auth_token` — as chaves são distintas e não devem ser unificadas, pois as duas aplicações podem coexistir no mesmo navegador.</span>

<span style="color: red;">ATENÇÃO: a rota `POST /api/auth/register-panel-admin` é PÚBLICA e cria usuário com papel `admin` (acesso irrestrito a todos os estabelecimentos). Esta rota deve ser protegida antes de qualquer publicação em ambiente produtivo.</span>

<br>

**3. TABELAS DO BANCO**

* `users` — `id (uuid, pk)`, `name`, `email (unique)`, `email_verified_at`, `password (hashed)`, `role`, `remember_token`, `timestamps`
* `restaurant_user` — `user_id (fk uuid)`, `restaurant_id (fk uuid)`, `timestamps`, PK composta (vínculo multitenant do Gestor)
* `restaurants` — consultada no login do painel para compor a lista de estabelecimentos do usuário
* `password_reset_tokens` — `email (pk)`, `token`, `created_at`
* `sessions` — `id (pk)`, `user_id`, `ip_address`, `user_agent`, `payload`, `last_activity`

Domínio de `users.role` (enum `App\Enums\UserRole`):

| Valor | Perfil | Alcance |
| :--- | :--- | :--- |
| `client` | Aluno UCSal | App do Aluno; cria e consulta os próprios pedidos |
| `manager` | Estabelecimento (Gestor) | Painel; apenas restaurantes vinculados em `restaurant_user` |
| `admin` | Administrador da plataforma | Painel; todos os restaurantes e rotas administrativas |

<br>

**4. REQUISITOS FUNCIONAIS (CASOS DE USO)**

<span style="color: blue; font-weight: bold; font-size: 1.1em;">Caso de Uso 01: Onboarding e Entrada no Aplicativo do Aluno</span>

**Descrição**
* Apresentar a proposta de valor do RetireJá ao visitante e oferecer os caminhos de entrada (login, cadastro ou navegação como visitante).

**Ações do Usuário**
* Visualizar a tela de apresentação;
* Optar por entrar com e-mail;
* Optar por continuar como visitante.

**Protótipo**
* Disponível em: Figma → App do Aluno → Onboarding

**Descrição da funcionalidade**

a) O acesso ao módulo não exige autenticação prévia; a rota `/onboarding` é pública;<br>
b) Ao ser acionada, o sistema deve exibir a tela de Onboarding com os seguintes componentes:<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) Marca e chamada principal "Retire na hora.";<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii) Botão **Entrar com e-mail**;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) Ao ser acionado, o sistema deve redirecionar para a rota `/login`;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iii) Botão **Continuar como visitante**;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) Ao ser acionado, o sistema deve redirecionar para a rota `/home` sem criar sessão;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2) O visitante deve poder navegar por estabelecimentos, cardápios e sacola;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(a) Ao tentar confirmar um pedido, o sistema deve interromper a operação e redirecionar para `/login`, preservando o destino de retorno (`returnTo = /payment`);<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(b) Concluído o login, o sistema deve retomar automaticamente o fluxo de confirmação, sem perda do conteúdo da sacola.

**Cenário BDD**
* **Dado** que sou visitante com itens na sacola, **Quando** aciono "Confirmar pedido", **Então** sou levado ao login e, após autenticar, retorno ao checkout com a sacola intacta.

<br>

<span style="color: blue; font-weight: bold; font-size: 1.1em;">Caso de Uso 02: Cadastro do Aluno por E-mail e Senha</span>

**Descrição**
* Permitir que o aluno crie sua conta na plataforma, recebendo automaticamente o perfil `client`.

**Ações do Usuário**
* Informar nome, e-mail, senha e confirmação de senha;
* Submeter o cadastro;
* Visualizar mensagens de erro de validação.

**Protótipo**
* Disponível em: Figma → App do Aluno → Criar conta

**Descrição da funcionalidade**

a) O usuário deve acessar a rota `/register` a partir da tela de Login ou do Onboarding;<br>
b) O sistema deve exibir a tela de **Criar conta** com os seguintes campos:<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) Campo **Nome** — texto, obrigatório, máximo de 255 caracteres;<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii) Campo **E-mail** — texto, obrigatório, formato de e-mail válido, máximo de 255 caracteres, único em `users`;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iii) Campo **Senha** — sigiloso, obrigatório, aderente à política padrão do Laravel (`Password::defaults()`);<br>
&nbsp;&nbsp;&nbsp;&nbsp;iv) Campo **Confirmar senha** — sigiloso, obrigatório, deve ser idêntico ao campo Senha;<br>
&nbsp;&nbsp;&nbsp;&nbsp;v) Botão **Criar conta**;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) Ao ser acionado, o sistema deve submeter `POST /api/auth/register` com o payload `{ name, email, password, password_confirmation }`;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2) O botão deve permanecer desabilitado e em estado de carregamento durante a requisição, impedindo duplo envio;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3) Ao receber HTTP 201, o sistema deve:<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(a) Persistir `access_token`, dados do usuário e `retireja_user_id` no armazenamento local;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(b) Redirecionar para o destino de retorno, quando existente, ou para `/home`;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4) Ao receber HTTP 422, o sistema deve exibir a primeira mensagem de erro retornada em `errors`, mantendo os dados já digitados, exceto os campos de senha;<br>
c) O backend deve criar o registro em `users` sempre com `role = client`, ignorando qualquer valor de papel enviado pelo cliente;<br>
d) O backend deve emitir o JWT imediatamente após a criação, com validade definida em `config('jwt.ttl')`, retornando `access_token`, `token_type`, `expires_in` e `user`.

**Cenário BDD**
* **Dado** um e-mail já cadastrado, **Quando** submeto o formulário, **Então** recebo HTTP 422 com a mensagem de e-mail já em uso e nenhum usuário é criado.

<br>

<span style="color: blue; font-weight: bold; font-size: 1.1em;">Caso de Uso 03: Login do Aluno (E-mail/Senha e Conta Google)</span>

**Descrição**
* Autenticar o aluno na aplicação, por credenciais próprias ou por conta Google federada via Firebase.

**Ações do Usuário**
* Informar e-mail e senha;
* Acionar entrada com conta Google;
* Visualizar mensagem de credenciais inválidas.

**Protótipo**
* Disponível em: Figma → App do Aluno → Entrar

**Descrição da funcionalidade**

a) O usuário deve acessar a rota `/login`, pública;<br>
b) O sistema deve exibir a tela **Entrar** com os seguintes componentes:<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) Campo **E-mail** — obrigatório, formato de e-mail válido;<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii) Campo **Senha** — obrigatório, sigiloso;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iii) Botão **Entrar**;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) Ao ser acionado, o sistema deve submeter `POST /api/auth/login`;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2) Ao receber HTTP 200, deve estabelecer a sessão local e redirecionar conforme o destino de retorno ou para `/home`;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3) Ao receber HTTP 401, deve exibir <span style="color: red;">"Credenciais inválidas"</span> sem indicar qual dos campos está incorreto;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iv) Botão **Entrar com Google**;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) O botão só deve ser renderizado quando as variáveis `VITE_FIREBASE_*` obrigatórias estiverem preenchidas (`isFirebaseConfigured()`);<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2) Ao ser acionado, o sistema deve abrir o popup do provedor Google e obter o `id_token` da credencial;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3) O sistema deve submeter `POST /api/auth/google` com `{ id_token }`, sem enviar cabeçalho de autorização;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4) O backend deve verificar assinatura, emissor, audiência e expiração do token junto às chaves públicas do Google;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(a) Sendo o token inválido, deve responder HTTP 401 com <span style="color: red;">"Token Google inválido."</span>;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(b) Não existindo usuário com o e-mail do token, deve criá-lo com `role = client` e senha aleatória de 32 caracteres;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(c) Existindo usuário com papel diferente de `client`, deve responder HTTP 403 orientando o uso do painel do estabelecimento;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(d) Existindo usuário `client` com nome divergente do token, deve atualizar o nome;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5) Falhando o popup por origem não autorizada (`auth/configuration-not-found`), o sistema deve exibir mensagem orientando o cadastro do domínio nos Domínios Autorizados do Firebase;<br>
&nbsp;&nbsp;&nbsp;&nbsp;v) Link **Criar conta** — redireciona para `/register` preservando o destino de retorno.

**Cenário BDD**
* **Dado** que um gestor tenta entrar pelo app do Aluno com sua conta Google, **Quando** o backend identifica papel `manager`, **Então** o acesso é negado com HTTP 403 e nenhuma sessão é criada.

<br>

<span style="color: blue; font-weight: bold; font-size: 1.1em;">Caso de Uso 04: Login no Painel do Estabelecimento</span>

**Descrição**
* Autenticar Administrador ou Gestor no painel e devolver, na mesma resposta, a lista de estabelecimentos que o usuário está autorizado a operar.

**Ações do Usuário**
* Informar e-mail e senha;
* Submeter o acesso;
* Visualizar mensagem de acesso restrito.

**Protótipo**
* Disponível em: Figma → Painel → Login

**Descrição da funcionalidade**

a) O usuário deve acessar a rota `/login` do painel, pública;<br>
b) O sistema deve exibir a tela de **Login do Painel** com os seguintes componentes:<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) Campo **E-mail** — obrigatório, formato de e-mail válido;<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii) Campo **Senha** — obrigatório, sigiloso;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iii) Botão **Entrar**;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) Ao ser acionado, o sistema deve submeter `POST /api/login`;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2) O backend deve autenticar pelo guard `api` e recuperar o usuário autenticado;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3) O backend deve validar o papel do usuário;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(a) Sendo `admin`, deve retornar TODOS os restaurantes ordenados por nome;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(b) Sendo `manager`, deve retornar apenas os restaurantes vinculados em `restaurant_user`, ordenados por nome;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(c) Sendo `client`, deve <span style="color: red;">invalidar imediatamente o token emitido</span> e responder HTTP 403 com "Acesso restrito ao painel do estabelecimento";<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4) A resposta de sucesso deve conter `{ token, user, restaurants[] }`, sem o invólucro `data`;<br>
c) Recebida a resposta, o painel deve:<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) Persistir o token em `auth_token`;<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii) Alimentar o contexto de autenticação com `user` e `restaurants`;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iii) Delegar ao contexto de tenant a seleção do estabelecimento ativo, conforme REF 007;<br>
d) Não havendo nenhum restaurante vinculado, o painel deve exibir estado vazio orientando o contato com o Administrador, sem quebrar a navegação.

**Cenário BDD**
* **Dado** um gestor vinculado a dois estabelecimentos, **Quando** efetua login, **Então** a resposta traz exatamente esses dois restaurantes e nenhum outro.

<br>

<span style="color: blue; font-weight: bold; font-size: 1.1em;">Caso de Uso 05: Manutenção de Sessão, Renovação e Encerramento</span>

**Descrição**
* Manter a sessão do usuário válida durante o uso, renovar o token quando aplicável e encerrar o acesso de forma segura.

**Ações do Usuário**
* Permanecer autenticado entre visitas;
* Encerrar a sessão.

**Protótipo**
* Disponível em: Figma → App do Aluno → Perfil / Painel → Barra lateral

**Descrição da funcionalidade**

a) Toda rota protegida da API deve exigir o middleware `auth:api`, recebendo o token no cabeçalho `Authorization: Bearer <token>`;<br>
b) Ao iniciar a aplicação, o frontend deve reidratar a sessão a partir do armazenamento local e confirmar sua validade;<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) Deve acionar `GET /api/auth/me`;<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii) Retornando HTTP 200, deve atualizar os dados do usuário em memória e no armazenamento local;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iii) Retornando HTTP 401, deve limpar a sessão local;<br>
c) O endpoint `POST /api/auth/refresh` deve emitir novo token a partir do token corrente;<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) Falhando a renovação, deve responder HTTP 401 com "Could not refresh token";<br>
d) O painel deve tratar HTTP 401 de forma centralizada na camada de serviço;<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) Deve remover `auth_token`;<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii) Havendo token anterior, deve redirecionar para `/login`;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iii) Deve tratar HTTP 403 exibindo <span style="color: red;">"Acesso negado: você não tem permissão para este restaurante"</span>;<br>
e) O botão **Sair** deve estar disponível no Perfil do aluno e na barra lateral do painel;<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) Ao ser acionado, o sistema deve submeter `POST /api/auth/logout` (app) ou `POST /api/logout` (painel);<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii) O backend deve invalidar o token e forçar sua inclusão na blacklist;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iii) O frontend deve limpar o armazenamento local mesmo que a chamada falhe;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) No app do Aluno, deve encerrar também a sessão do Firebase;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2) Deve redirecionar para `/onboarding` (app) ou `/login` (painel).

**Cenário BDD**
* **Dado** um token expirado, **Quando** o painel consulta qualquer recurso, **Então** a sessão local é descartada e o usuário é conduzido ao login sem mensagem de erro técnica.

<br>

**5. REGRAS PENDENTES DE DECISÃO**

<span style="color: red; font-weight: bold;">As regras abaixo constam do escopo institucional do RetireJá e NÃO estão implementadas. Devem ser aprovadas antes do desenvolvimento:</span>

a) Restrição de cadastro e login do Aluno a domínios institucionais da UCSal;<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) Definir a lista de domínios aceitos;<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii) Aplicar a regra tanto em `POST /api/auth/register` quanto em `POST /api/auth/google`;<br>
b) Verificação de e-mail — a coluna `email_verified_at` existe e nunca é preenchida;<br>
c) Fluxo de recuperação de senha — a tabela `password_reset_tokens` existe e não há rota que a utilize;<br>
d) Proteção da rota pública `POST /api/auth/register-panel-admin`;<br>
e) Interface de vínculo de Gestor a estabelecimento — a tabela `restaurant_user` só pode ser populada diretamente no banco.
