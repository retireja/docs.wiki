<span style="color: red; font-weight: bold;">Cópia Sigilosa: Proibida a divulgação e impressão deste documento.</span>

# RetireJá — Wiki de Especificação de Requisitos (PDS)

Plataforma onde estabelecimentos da vila universitária da UCSal realizam cadastro e disponibilizam um link para que os alunos realizem pedidos com retirada agendada, sem fila.

<br>

## 1. Arquitetura de Aplicações

| Aplicação | Repositório / Pasta | Público | Descrição |
| :--- | :--- | :--- | :--- |
| API | `retireja-api` | — | Backend Laravel 13 (PHP 8.3), autenticação JWT, regras de negócio de pedido. |
| App do Aluno | `retireja-frontend` | <span style="color: blue;">Aluno UCSal</span> | Aplicação mobile-first (largura máx. 480px) de descoberta, pedido e acompanhamento. |
| Painel | `retireja-admin` | <span style="color: blue;">Administrador / Estabelecimento</span> | Painel multitenant de cardápio, operação de pedidos e configurações. |

<br>

## 2. Índice de Documentos

> 📖 **Comece por aqui:** [Visão geral do projeto](APRESENTACAO-TCC) — o que já foi construído, explicado sem exigir leitura de código. Documento de alinhamento do grupo e do orientador.

| REF | Documento | Ator | Situação |
| :--- | :--- | :--- | :--- |
| REF 001 | [PDS 001 Autenticacao e Acesso](PDS-001-Autenticacao-e-Acesso) | <span style="color: blue;">Aluno UCSal / Administrador / Estabelecimento</span> | Implementado |
| REF 002 | [PDS 002 Catalogo e Montagem do Pedido](PDS-002-Catalogo-e-Montagem-do-Pedido) | <span style="color: blue;">Aluno UCSal</span> | Implementado |
| REF 003 | [PDS 003 Checkout Pagamento PIX e Retirada](PDS-003-Checkout-Pagamento-PIX-e-Retirada) | <span style="color: blue;">Aluno UCSal</span> | Implementado (pagamento em modo simulado) |
| REF 004 | [PDS 004 Acompanhamento de Pedidos do Aluno](PDS-004-Acompanhamento-de-Pedidos-do-Aluno) | <span style="color: blue;">Aluno UCSal</span> | Implementado |
| REF 005 | [PDS 005 Painel Gestao de Cardapio](PDS-005-Painel-Gestao-de-Cardapio) | <span style="color: blue;">Estabelecimento / Administrador</span> | Implementado |
| REF 006 | [PDS 006 Painel Gestao Operacional de Pedidos](PDS-006-Painel-Gestao-Operacional-de-Pedidos) | <span style="color: blue;">Estabelecimento / Administrador</span> | Implementado |
| REF 007 | [PDS 007 Painel Configuracoes e Multitenant](PDS-007-Painel-Configuracoes-e-Multitenant) | <span style="color: blue;">Estabelecimento / Administrador</span> | Implementado |
| REF 008 | [PDS 008 Administracao Global da Plataforma](PDS-008-Administracao-Global-da-Plataforma) | <span style="color: blue;">Administrador</span> | Implementado |
| REF 009 | Recomendação por Clusterização de Perfis (IA) | <span style="color: blue;">Aluno UCSal</span> | <span style="color: red;">Não iniciado — aguardando especificação</span> |
| REF 010 | Mapeamento e Análise de Desperdícios | <span style="color: blue;">Estabelecimento / Administrador</span> | <span style="color: red;">Não iniciado — aguardando especificação</span> |

<br>

## 3. Estado Atual x Escopo Institucional

<span style="color: red; font-weight: bold;">ATENÇÃO: os dois diferenciais acadêmicos do RetireJá — clusterização de perfis para recomendação de lanches (IA) e mapeamento/análise de desperdícios — NÃO possuem implementação no código-fonte analisado. Não existem tabelas, serviços, rotas ou telas para esses módulos. Os documentos REF 009 e REF 010 devem ser elaborados antes do início do desenvolvimento.</span>

<span style="color: red;">ATENÇÃO: não há, hoje, restrição de domínio de e-mail institucional (@ucsal.br / @pro.ucsal.br) no cadastro nem no login com Google. Qualquer e-mail é aceito como perfil `client`. Ver REF 001, item de Regras Pendentes.</span>

<br>

## 4. Convenções destes Documentos

a) Todo documento inicia com a tabela de metadados (Ator, Referência, Elaborado por, Aprovado por);<br>
b) A seção **Descrição da funcionalidade** obedece à hierarquia de listas:<br>
&nbsp;&nbsp;&nbsp;&nbsp;i) Nível 1 — letras minúsculas: a), b), c);<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii) Nível 2 — algarismos romanos: i), ii), iii);<br>
&nbsp;&nbsp;&nbsp;&nbsp;iii) Nível 3 — números: 1), 2), 3);<br>
&nbsp;&nbsp;&nbsp;&nbsp;iv) Nível 4 — letras entre parênteses: (a), (b), (c);<br>
c) Textos em <span style="color: blue;">azul</span> identificam Atores e Casos de Uso;<br>
d) Textos em <span style="color: red;">vermelho</span> identificam alertas, regras críticas e pendências;<br>
e) A descrição é orientada a eventos e escrita para leitura em BDD (Dado / Quando / Então).
