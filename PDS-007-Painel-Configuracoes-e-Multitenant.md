<span style="color: red; font-weight: bold;">Cópia Sigilosa: Proibida a divulgação e impressão deste documento.</span>

| **RETIREJÁ**<br>**PAINEL — CONFIGURAÇÕES DO ESTABELECIMENTO E CONTEXTO MULTITENANT** | |
| :--- | :--- |
| **Ator:** | <span style="color: blue;">Estabelecimento (Gestor) / Administrador</span> |
| **Referência:** | REF 007 |
| **Elaborado/revisado por** | Vitor Ferreira |
| **Data** | 27/08/2026 |
| **Aprovado por** | |
| **Data** | |

<br>

**1. INTRODUÇÃO**

O objetivo deste documento é estabelecer requisitos para o desenvolvimento do módulo **Configurações do Estabelecimento e Contexto Multitenant** do painel.

Este módulo possui como finalidade duas responsabilidades complementares: determinar sobre qual estabelecimento o operador está trabalhando a cada instante — condição para o isolamento de dados entre os estabelecimentos da vila universitária — e permitir a manutenção do cadastro desse estabelecimento, em especial da janela de funcionamento, que governa a validação de horário de retirada dos pedidos.

A funcionalidade deve ser desenvolvida de forma eficiente, preconizando as boas práticas de desenvolvimento, experiência do usuário e layout seguindo os padrões estabelecidos no sistema.

<br>

**2. TECNOLOGIAS DE DESENVOLVIMENTO**

**Backend:** Laravel 13 (PHP 8.3) — `RestaurantController`, `RestaurantService`, `RestaurantResource`, middleware `restaurant.access`

**Frontend:** React 18 + Vite + TypeScript (`retireja-admin`), contexto de tenant em Context API com persistência em `localStorage`

<span style="color: red;">ATENÇÃO: o padrão institucional de requisitos prevê Frontend em Nuxt (Vue 3). A base implementada utiliza React 18 + Vite. Este documento descreve o sistema como ele existe.</span>

<span style="color: red; font-weight: bold;">ATENÇÃO — REGRA VITAL DE ISOLAMENTO: o estabelecimento ativo é a chave de TODA consulta e mutação do painel — produtos, pedidos e configurações. Trocar o estabelecimento ativo DEVE invalidar integralmente o cache de dados do estabelecimento anterior. Nenhum dado pode vazar de um estabelecimento para outro na interface.</span>

<span style="color: red; font-weight: bold;">ATENÇÃO — FORMATO DE `open_hours`: o campo é a única fonte de verdade da janela de retirada e DEVE respeitar estritamente a máscara `HH:MM-HH:MM`. Qualquer outro formato faz TODOS os pedidos do estabelecimento serem recusados pela API com HTTP 422. A tela de Ajustes NÃO valida a máscara hoje — ver Caso de Uso 02.</span>

<span style="color: red;">ATENÇÃO: `RestaurantResource` expõe o mesmo valor sob as chaves `open_hours` (app do Aluno) e `opening_hours` (painel). Os dois nomes referem-se à mesma coluna e devem permanecer sincronizados enquanto a duplicidade existir.</span>

<br>

**3. TABELAS DO BANCO**

* `restaurants` — `id (uuid, pk)`, `name`, `open_hours`, `address (null)`, `phone (32, null)`, `logo_url (2048, null)`, `timestamps`
* `restaurant_user` — vínculo do Gestor com os estabelecimentos que pode operar
* `users` — papel do operador, determinante do alcance da listagem

<br>

**4. REQUISITOS FUNCIONAIS (CASOS DE USO)**

<span style="color: blue; font-weight: bold; font-size: 1.1em;">Caso de Uso 01: Seleção do Estabelecimento Ativo</span>

**Descrição**
* Determinar e permitir a troca do estabelecimento sobre o qual todas as telas do painel operam.

**Ações do Usuário**
* Visualizar o estabelecimento corrente;
* Trocar de estabelecimento.

**Protótipo**
* Disponível em: Figma → Painel → Cabeçalho → Seletor de estabelecimento

**Descrição da funcionalidade**

a) O usuário deve estar logado no sistema com o perfil de <span style="color: blue;">Estabelecimento (Gestor)</span> ou <span style="color: blue;">Administrador</span>, e ter acesso ao módulo;<br>
b) Concluído o login, a lista de estabelecimentos autorizados é recebida na própria resposta de autenticação, conforme o documento REF 001;<br>
c) Ao inicializar, o contexto de tenant deve determinar o estabelecimento ativo:<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) Não havendo nenhum estabelecimento na lista, o estabelecimento ativo deve permanecer nulo;<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii) Havendo estabelecimento previamente escolhido e registrado em `active_restaurant_id`, e estando ele presente na lista autorizada, deve ser restaurado;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iii) Nos demais casos, deve ser adotado o primeiro estabelecimento da lista;<br>
d) O sistema deve exibir o **Seletor de estabelecimento** no cabeçalho do painel, com o seguinte comportamento:<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) Havendo apenas um estabelecimento autorizado, deve exibir somente o nome, sem controle de troca;<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii) Havendo dois ou mais, deve exibir lista de seleção com todos os estabelecimentos autorizados;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) Ao ser selecionado um estabelecimento, o sistema deve:<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(a) Definir o novo estabelecimento ativo no contexto;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(b) Registrar a escolha em `active_restaurant_id`, preservando-a entre sessões;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(c) Provocar a recarga das consultas de produtos, pedidos e configurações, que são indexadas pelo identificador do estabelecimento;<br>
e) Toda tela do painel deve abster-se de disparar consultas enquanto não houver estabelecimento ativo;<br>
f) A barra lateral deve exibir os itens **Pedidos**, **Fluxo**, **Produtos** e **Ajustes**;<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) O item Pedidos deve exibir marcador com a quantidade de pedidos aguardando aceite;<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii) O item Fluxo deve exibir marcador com a quantidade de pedidos prontos;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iii) A barra deve conter a ação de encerramento de sessão;<br>
g) <span style="color: red;">PENDÊNCIA: não existe rota protegida no painel. As telas do painel são acessíveis sem sessão, resultando em requisições sem autorização e em erro HTTP 401 tratado apenas na camada de serviço. Deve ser implementado componente de rota protegida análogo ao existente no app do Aluno.</span>

**Cenário BDD**
* **Dado** um gestor com dois estabelecimentos, **Quando** troca o estabelecimento ativo no cabeçalho, **Então** as telas de Produtos e Pedidos passam a exibir exclusivamente os dados do novo estabelecimento.

<br>

<span style="color: blue; font-weight: bold; font-size: 1.1em;">Caso de Uso 02: Manutenção do Cadastro do Estabelecimento</span>

**Descrição**
* Permitir a atualização dos dados cadastrais do estabelecimento ativo, incluindo a janela de funcionamento utilizada na validação dos pedidos.

**Ações do Usuário**
* Consultar os dados cadastrais;
* Alterar nome, endereço, telefone e horário;
* Salvar as alterações.

**Protótipo**
* Disponível em: Figma → Painel → Ajustes

**Descrição da funcionalidade**

a) O usuário deve acionar o item **Ajustes** da barra lateral;<br>
b) Ao ser acionada, a tela deve requisitar `GET /api/restaurants/{restaurantId}`;<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) Durante o carregamento, deve exibir indicador de progresso;<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii) Falhando a requisição, deve exibir a mensagem devolvida e o botão **Tentar novamente**;<br>
c) Recebidos os dados, o sistema deve preencher o formulário com os valores correntes, adotando texto vazio para atributos nulos;<br>
d) O sistema deve exibir a tela de **Ajustes** com os seguintes campos:<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) Campo **Nome do restaurante** — texto, máximo de 255 caracteres;<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii) Campo **Endereço** — texto, máximo de 500 caracteres;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iii) Campo **Telefone** — texto, máximo de 32 caracteres;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iv) Campo **Instruções de retirada** — texto multilinha, vinculado ao atributo `opening_hours`;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) <span style="color: red; font-weight: bold;">DIVERGÊNCIA CRÍTICA: o rótulo apresentado ao operador é "Instruções de retirada", mas o campo grava diretamente `restaurants.open_hours`, que a API exige no formato `HH:MM-HH:MM`. Um texto livre digitado neste campo faz TODOS os pedidos do estabelecimento serem recusados com "Restaurant open hours format must be \"HH:MM-HH:MM\"." A correção é obrigatória antes de qualquer uso operacional.</span>;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2) O campo deve ser renomeado para **Horário de funcionamento**, com máscara de entrada e validação no cliente;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3) O backend deve passar a validar a máscara na gravação, e não apenas na criação do pedido;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4) Instruções de retirada em texto livre, se desejadas, devem receber coluna própria em `restaurants`;<br>
&nbsp;&nbsp;&nbsp;&nbsp;v) Botão **Salvar**;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) Ao ser acionado, o sistema deve submeter `PUT /api/restaurants/{restaurantId}` com nome, endereço, telefone e horário;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2) O backend deve aceitar indistintamente `open_hours` e `opening_hours`, gravando ambos na mesma coluna;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3) Recebendo HTTP 200, o sistema deve invalidar a consulta do estabelecimento e emitir o aviso "Alterações salvas";<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4) Falhando a operação, deve emitir aviso destrutivo com a mensagem devolvida pela API;<br>
e) O acesso à alteração é governado pelo middleware `restaurant.access`, nos termos do documento REF 005;<br>
f) <span style="color: red;">PENDÊNCIA: o atributo `logo_url` existe na base e é aceito pela API, mas não possui campo correspondente na tela nem mecanismo de upload de imagem. O mesmo vale para `products.image_url`.</span>

**Cenário BDD**
* **Dado** que informo "Seg a Sex das 7h às 22h" no campo de horário, **Quando** um aluno tenta pedir, **Então** a API recusa o pedido com erro de formato de janela de funcionamento.

<br>

<span style="color: blue; font-weight: bold; font-size: 1.1em;">Caso de Uso 03: Preferências de Notificação e Grade Semanal</span>

**Descrição**
* Permitir que o estabelecimento configure os alertas operacionais que deseja receber e a grade de funcionamento por dia da semana.

**Ações do Usuário**
* Ativar ou desativar cada tipo de alerta;
* Definir o horário de cada dia da semana.

**Protótipo**
* Disponível em: Figma → Painel → Ajustes → Notificações

**Descrição da funcionalidade**

a) A tela de Ajustes deve apresentar o bloco **Notificações**, com as seguintes opções:<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) **Novos pedidos** — alerta quando um pedido chega;<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii) **Pedido pronto** — notificar o estudante automaticamente;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iii) **Cancelamentos** — receber e-mail em cancelamentos;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iv) **Som de alerta** — tocar som a cada novo pedido;<br>
b) A tela deve apresentar o bloco **Grade semanal**, com horário de abertura e fechamento para cada dia da semana e indicação de dia sem funcionamento;<br>
c) <span style="color: red; font-weight: bold;">PENDÊNCIA CRÍTICA: os dois blocos são inteiramente decorativos. As preferências de notificação e a grade semanal são mantidas apenas em memória, não são enviadas ao servidor, não são persistidas e não produzem qualquer efeito. O operador é induzido a acreditar que configurou alertas inexistentes.</span>;<br>
d) Para que os blocos se tornem funcionais, devem ser especificados:<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) A modelagem de persistência das preferências, por estabelecimento;<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii) O mecanismo de alerta sonoro e de notificação do navegador no painel;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iii) A notificação automática do aluno, dependente do módulo pendente descrito no documento REF 004;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iv) O envio de e-mail em cancelamentos;<br>
&nbsp;&nbsp;&nbsp;&nbsp;v) A substituição do campo único `open_hours` por grade por dia da semana;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) A alteração impacta diretamente a validação de retirada descrita no documento REF 003;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2) Deve contemplar o caso de janela que atravessa a meia-noite;<br>
e) <span style="color: red;">Enquanto a implementação não ocorrer, recomenda-se ocultar ambos os blocos da interface, evitando expectativa indevida do estabelecimento.</span>

**Cenário BDD**
* **Dado** que ativo "Som de alerta" e salvo, **Quando** um novo pedido chega, **Então** nenhum som é emitido — comportamento a corrigir.
