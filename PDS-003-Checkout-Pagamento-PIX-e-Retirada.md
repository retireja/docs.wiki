<span style="color: red; font-weight: bold;">Cópia Sigilosa: Proibida a divulgação e impressão deste documento.</span>

| **RETIREJÁ**<br>**CHECKOUT, PAGAMENTO PIX E AGENDAMENTO DE RETIRADA** | |
| :--- | :--- |
| **Ator:** | <span style="color: blue;">Aluno UCSal (autenticado)</span> |
| **Referência:** | REF 003 |
| **Elaborado/revisado por** | Vitor Ferreira |
| **Data** | 27/08/2026 |
| **Aprovado por** | |
| **Data** | |

<br>

**1. INTRODUÇÃO**

O objetivo deste documento é estabelecer requisitos para o desenvolvimento do módulo **Checkout, Pagamento PIX e Agendamento de Retirada**.

Este módulo possui como finalidade converter a sacola montada pelo aluno em um pedido efetivo no RetireJá, aplicando as regras de negócio de janela de retirada, disponibilidade de itens e cálculo de valor, e conduzindo o aluno pelo pagamento até a emissão do comprovante de retirada.

A funcionalidade deve ser desenvolvida de forma eficiente, preconizando as boas práticas de desenvolvimento, experiência do usuário e layout seguindo os padrões estabelecidos no sistema.

<br>

**2. TECNOLOGIAS DE DESENVOLVIMENTO**

**Backend:** Laravel 13 (PHP 8.3) — `OrderController`, `StoreOrderRequest`, `OrderService`, `PaymentService`, transações via `DB::transaction` e `lockForUpdate`

**Frontend:** React 18 + Vite + TypeScript (`retireja-frontend`)

<span style="color: red;">ATENÇÃO: o padrão institucional de requisitos prevê Frontend em Nuxt (Vue 3). A base implementada utiliza React 18 + Vite. Este documento descreve o sistema como ele existe.</span>

<span style="color: red; font-weight: bold;">ATENÇÃO — PAGAMENTO SIMULADO: o `PaymentService` NÃO integra nenhum provedor PIX real. O método `confirmPixPayment` retorna incondicionalmente `payment_status = CONFIRMED` com uma referência aleatória. Nenhum QR Code, código copia-e-cola ou conciliação bancária existe na implementação atual. O sistema NÃO PODE operar com dinheiro real até que a integração com PSP seja especificada e homologada.</span>

<span style="color: red;">ATENÇÃO: o valor total do pedido DEVE ser sempre calculado no backend, a partir do preço vigente em `products`. O total informado pelo cliente jamais deve ser aceito.</span>

<span style="color: red;">ATENÇÃO: a criação do pedido e a atualização de status devem ocorrer dentro de transação de banco, com bloqueio pessimista (`lockForUpdate`) sobre o pedido, evitando transição concorrente entre app e painel.</span>

<br>

**3. TABELAS DO BANCO**

* `orders` — `id (uuid, pk)`, `user_id (fk)`, `restaurant_id (fk)`, `status (30)`, `pickup_time (datetime)`, `total (decimal 12,2)`, `notes (text)`, `timestamps`
* `order_items` — `id (uuid, pk)`, `order_id (fk)`, `product_id (fk)`, `quantity (int)`, `notes (1000)`, `timestamps`
* `products` — consultada para validação de disponibilidade e apuração de preço
* `restaurants` — consultada para validação da janela `open_hours`
* `users` — proprietário do pedido

<span style="color: red;">PENDÊNCIA DE MODELAGEM: não existe tabela de pagamentos. A referência retornada pela confirmação de pagamento não é persistida, e o pedido não guarda registro do estado de quitação. A criação de `payments` (`order_id`, `provider`, `reference`, `status`, `amount`, `paid_at`) é pré-requisito da integração real.</span>

<span style="color: red;">PENDÊNCIA DE MODELAGEM: `order_items` não armazena o preço praticado no momento da compra. Uma alteração posterior de preço em `products` distorce a reconstituição histórica do pedido. Recomenda-se a coluna `unit_price` em `order_items`.</span>

<br>

**4. REQUISITOS FUNCIONAIS (CASOS DE USO)**

<span style="color: blue; font-weight: bold; font-size: 1.1em;">Caso de Uso 01: Confirmação do Pedido e Escolha do Horário de Retirada</span>

**Descrição**
* Apresentar o resumo do pedido, permitir a escolha da antecedência de retirada e coletar o aceite do aluno.

**Ações do Usuário**
* Conferir o resumo do pedido;
* Selecionar o horário de retirada;
* Confirmar o pedido.

**Protótipo**
* Disponível em: Figma → App do Aluno → Confirmar pedido

**Descrição da funcionalidade**

a) O usuário deve acessar a rota `/payment` a partir da sacola;<br>
b) O sistema deve exibir a tela **Confirmar pedido** com os seguintes componentes:<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) Bloco **Resumo do pedido**;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) Deve listar cada item no formato "quantidade × nome" com o subtotal correspondente;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2) Deve exibir a linha **Total** com o somatório;<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii) Bloco **Horário de retirada**;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) Deve apresentar as opções de antecedência 15, 30, 45 e 60 minutos;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2) A opção de 15 minutos deve vir pré-selecionada;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3) A opção selecionada deve receber destaque visual de estado ativo;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4) O horário efetivo de retirada deve ser calculado como o instante corrente acrescido da antecedência escolhida, convertido para o formato ISO 8601;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iii) Bloco **Pagamento**;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) Deve exibir o método PIX como única forma de pagamento, com o subtítulo "Aprovação instantânea";<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2) Deve exibir o aviso de que o QR Code será apresentado após a confirmação;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iv) Botão **Confirmar pedido**;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) Ao ser acionado, o sistema deve verificar a existência de sessão autenticada;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(a) Não havendo sessão, deve redirecionar para `/login` com destino de retorno `/payment`, mantendo a tela em estado de carregamento até a conclusão da navegação, sem exibir erro;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2) Havendo sessão, deve submeter `POST /api/orders` conforme o Caso de Uso 02;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3) Deve permanecer desabilitado e em estado de processamento durante a requisição;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4) Concluída a criação com sucesso, deve esvaziar a sacola, remover o estabelecimento corrente e redirecionar para `/order/{orderId}`;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5) Falhando a criação, deve exibir <span style="color: red;">"Não foi possível processar o pedido. Tente novamente."</span> e reabilitar o botão, <span style="color: red;">preservando integralmente a sacola</span>.

**Cenário BDD**
* **Dado** que confirmo um pedido sem estar autenticado, **Quando** concluo o login, **Então** retorno ao checkout com a sacola preservada e posso confirmar novamente.

<br>

<span style="color: blue; font-weight: bold; font-size: 1.1em;">Caso de Uso 02: Criação do Pedido e Aplicação das Regras de Negócio</span>

**Descrição**
* Registrar o pedido na base após validar credenciais, disponibilidade de itens, janela de retirada e apurar o valor devido.

**Ações do Usuário**
* Submeter o pedido (ação disparada pelo Caso de Uso 01).

**Protótipo**
* Não aplicável — regra de servidor.

**Descrição da funcionalidade**

a) O endpoint `POST /api/orders` deve exigir os middlewares `auth:api` e `client`;<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) Usuário com papel diferente de `client` deve receber HTTP 403;<br>
b) O sistema deve validar o corpo da requisição segundo `StoreOrderRequest`:<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) `restaurant_id` — obrigatório, UUID, existente em `restaurants`;<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii) `pickup_time` — obrigatório, data válida, posterior ao instante corrente;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iii) `items` — obrigatório, vetor com ao menos um elemento;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iv) `items.*.product_id` — obrigatório, UUID, existente em `products`;<br>
&nbsp;&nbsp;&nbsp;&nbsp;v) `items.*.quantity` — obrigatório, inteiro, mínimo 1;<br>
&nbsp;&nbsp;&nbsp;&nbsp;vi) `items.*.notes` — opcional, texto, máximo de 1000 caracteres;<br>
c) O identificador do usuário deve ser obtido EXCLUSIVAMENTE do token autenticado, nunca do corpo da requisição;<br>
d) O sistema deve aplicar as regras de horário de retirada:<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) O horário deve ser interpretado no fuso configurado em `app.timezone`;<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii) Deve ser de, no mínimo, 15 minutos após o instante corrente;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) Em caso de violação, retornar HTTP 422 com <span style="color: red;">"Pickup time must be at least 15 minutes from now."</span>;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iii) Deve ser de, no máximo, 7 dias após o instante corrente;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) Em caso de violação, retornar HTTP 422 com <span style="color: red;">"Pickup time must be within 7 days from now."</span>;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iv) Deve estar contido na janela `open_hours` do estabelecimento, no mesmo dia da retirada;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) O campo `open_hours` deve obedecer ao formato `HH:MM-HH:MM`;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(a) Estando vazio, retornar "Restaurant open hours are not configured.";<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(b) Estando em formato inválido, retornar "Restaurant open hours format must be \"HH:MM-HH:MM\".";<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(c) Sendo o fim menor ou igual ao início, retornar "Restaurant open hours must have an end time after start time.";<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2) Estando o horário fora da janela, retornar "Pickup time must be within the restaurant open hours window.";<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3) <span style="color: red;">RESTRIÇÃO CONHECIDA: a janela não contempla estabelecimentos que atravessam a meia-noite (ex.: 18:00-02:00) nem diferenciação por dia da semana.</span>;<br>
e) O sistema deve validar os itens do pedido:<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) Todos os produtos devem pertencer ao `restaurant_id` informado e possuir `available = true`;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) Havendo qualquer divergência, retornar HTTP 422 com "Some products are invalid or unavailable for this restaurant.";<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii) Toda quantidade deve ser maior ou igual a 1;<br>
f) O sistema deve apurar o total somando `products.price` multiplicado pela quantidade de cada item, com duas casas decimais;<br>
g) Aprovadas todas as regras, o sistema deve persistir o pedido dentro de uma transação:<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) Deve gravar `orders` com `status = RECEIVED`;<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii) Deve gravar um registro em `order_items` para cada item, com quantidade e observações;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iii) Deve retornar HTTP 201 com o pedido e seus relacionamentos carregados.

**Cenário BDD**
* **Dado** um estabelecimento com funcionamento das 08:00 às 20:00, **Quando** solicito retirada às 21:00, **Então** o pedido é recusado com HTTP 422 e nada é gravado em `orders` ou `order_items`.

<br>

<span style="color: blue; font-weight: bold; font-size: 1.1em;">Caso de Uso 03: Confirmação do Pagamento PIX</span>

**Descrição**
* Registrar a quitação do pedido e liberá-lo para produção pelo estabelecimento.

**Ações do Usuário**
* Efetuar o pagamento;
* Aguardar a confirmação.

**Protótipo**
* Disponível em: Figma → App do Aluno → Pagamento PIX

**Descrição da funcionalidade**

a) O endpoint `POST /api/orders/{orderId}/payment/confirm` deve exigir o middleware `auth:api`;<br>
b) O sistema deve autorizar a operação apenas ao proprietário do pedido ou a usuário com papel `admin`;<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) Não atendida a condição, deve responder HTTP 403;<br>
c) A operação deve ocorrer em transação, com bloqueio pessimista do pedido;<br>
d) O sistema deve acionar o serviço de pagamento e avaliar o retorno:<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) Sendo `payment_status = CONFIRMED` e estando o pedido em `RECEIVED`, deve promovê-lo a `PREPARING`;<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii) Estando o pedido em qualquer outro estado, deve manter o estado corrente sem gerar erro;<br>
e) A resposta deve conter `payment_status`, `reference` e o pedido atualizado;<br>
f) <span style="color: red; font-weight: bold;">PENDÊNCIA CRÍTICA: a implementação atual retorna sempre CONFIRMED, sem QR Code, sem código copia-e-cola, sem verificação junto a instituição financeira e sem persistência da referência. Além disso, o aplicativo do Aluno NÃO aciona este endpoint em nenhum ponto do fluxo — o pedido permanece em RECEIVED até que o estabelecimento o aceite manualmente pelo painel. A especificação da integração real com provedor PIX é pré-requisito de qualquer operação com valores.</span>

**Cenário BDD**
* **Dado** um pedido de outro aluno, **Quando** aciono a confirmação de pagamento, **Então** recebo HTTP 403 e o status do pedido permanece inalterado.

<br>

<span style="color: blue; font-weight: bold; font-size: 1.1em;">Caso de Uso 04: Comprovante de Retirada</span>

**Descrição**
* Entregar ao aluno o número do pedido e as instruções de retirada no balcão.

**Ações do Usuário**
* Visualizar o número do pedido;
* Acompanhar o pedido;
* Retornar ao início.

**Protótipo**
* Disponível em: Figma → App do Aluno → Pedido confirmado

**Descrição da funcionalidade**

a) O usuário deve ser conduzido à rota `/order/{orderId}` imediatamente após a criação do pedido;<br>
b) O sistema deve exibir a tela de **Confirmação** com os seguintes componentes:<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) Confirmação visual de sucesso com a mensagem "Prontinho!";<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii) Bloco **Número do pedido**;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) Deve apresentar o identificador abreviado no formato `#RJ-XXXX`, correspondente aos quatro últimos caracteres do UUID em caixa alta;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iii) Bloco **Local de retirada** com endereço e balcão;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iv) Bloco **Previsão** com a estimativa de preparo;<br>
&nbsp;&nbsp;&nbsp;&nbsp;v) Instrução "Apresente este número no balcão";<br>
&nbsp;&nbsp;&nbsp;&nbsp;vi) Botão **Acompanhar pedido**;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) Ao ser acionado, deve redirecionar para `/orders`, conforme o documento REF 004;<br>
&nbsp;&nbsp;&nbsp;&nbsp;vii) Botão **Voltar ao início**;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) Ao ser acionado, deve redirecionar para `/home`;<br>
c) <span style="color: red;">O local e a previsão de retirada são hoje textos fixos na interface. Devem passar a refletir `restaurants.address` e `orders.pickup_time` do pedido efetivamente criado.</span>

**Cenário BDD**
* **Dado** um pedido recém-criado, **Quando** a tela de confirmação é exibida, **Então** o número apresentado corresponde aos quatro últimos caracteres do identificador do pedido.

<br>

<span style="color: blue; font-weight: bold; font-size: 1.1em;">Caso de Uso 05: Definição do Local de Retirada</span>

**Descrição**
* Permitir que o aluno selecione o ponto de retirada de referência dentro da vila universitária.

**Ações do Usuário**
* Visualizar os pontos disponíveis;
* Selecionar um ponto;
* Confirmar o local.

**Protótipo**
* Disponível em: Figma → App do Aluno → Local de retirada

**Descrição da funcionalidade**

a) O usuário deve acessar a rota `/pickup-picker` a partir do cabeçalho da Home;<br>
b) O sistema deve exibir a tela **Local de retirada** com os seguintes componentes:<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) Título da região "Vila Universitária";<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii) Lista de pontos de retirada;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) O ponto selecionado deve receber marcação visual;<br>
&nbsp;&nbsp;&nbsp;&nbsp;iii) Botão **Confirmar local**;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) Ao ser acionado, deve retornar à tela anterior;<br>
c) <span style="color: red;">PENDÊNCIA: a lista de pontos é estática na interface e a escolha não é enviada ao backend nem influencia o pedido. Deve-se definir se o ponto de retirada é atributo do estabelecimento ou do pedido antes da implementação definitiva.</span>

**Cenário BDD**
* **Dado** que seleciono um ponto de retirada, **Quando** retorno à Home, **Então** o cabeçalho exibe o ponto escolhido.
