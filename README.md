# MTG Deck Manager – Gerenciador de Decks de Magic: The Gathering

Aplicação web acadêmica desenvolvida para o curso de **Ciência da Computação da SPTech**.  
O projeto permite que jogadores de **Magic: The Gathering** criem, organizem e gerenciem seus decks de Commander/EDH de forma simples e intuitiva.

Este documento unifica a documentação para o usuário final e as especificações técnicas da arquitetura em um único arquivo.

---

## 📌 Índice

- [Sobre o projeto](#sobre-o-projeto)
- [Funcionalidades](#funcionalidades)
- [Arquitetura do sistema](#arquitetura-do-sistema)
- [Tecnologias utilizadas](#tecnologias-utilizadas)
- [Estrutura de diretórios](#estrutura-de-diretórios)
- [Modelo de dados](#modelo-de-dados)
- [API – Rotas e Controllers](#api--rotas-e-controllers)
- [Fluxo de dados – exemplo](#fluxo-de-dados--exemplo)
- [Como executar o projeto](#como-executar-o-projeto)
- [Guia rápido de uso](#guia-rápido-de-uso)
- [Segurança e validações](#segurança-e-validações)
- [Pontos de melhoria e sugestões](#pontos-de-melhoria-e-sugestões)
- [Contribuição](#contribuição)
- [Licença](#licença)

---

## Sobre o projeto

O **MTG Deck Manager** é uma aplicação web para gerenciamento de decks de Magic: The Gathering.  
O sistema permite cadastro e autenticação de usuários, criação de decks, busca de cartas, adição e remoção de cartas em diferentes boards, além de dashboards com informações agregadas.

O projeto é acadêmico, desenvolvido para a SPTech, e tem como objetivo aplicar conceitos de:

- Desenvolvimento web full stack;
- Arquitetura MVC;
- Modelagem de banco de dados relacional;
- APIs REST;
- Organização de projeto e documentação técnica.

**Status:** projeto acadêmico em desenvolvimento.

---

## Funcionalidades

### 👤 Usuário
- Cadastro de novos usuários.
- Login com validação de e-mail e senha.
- Associação entre credenciais de acesso e dados do perfil.

### 🃏 Decks
- Criação de decks com nome, comandante e identidade de cor.
- Listagem de decks por usuário.
- Visualização detalhada de um deck.
- Atualização e remoção de decks com verificação de propriedade.
- Listagem de cartas de um deck.
- Adição e remoção de cartas em boards específicos.
- Adição de cartas em lote.
- Controle de quantidade de cartas por board.

### 🔎 Cartas
- Busca de possíveis comandantes por nome.
- Verificação de existência de cartas em lote.
- Busca simples por nome, com filtros e paginação.
- Busca avançada por nome, cores, identidade de cor, custo de mana, tipo e texto.

### 📊 Dashboard
- Dados agregados do perfil do usuário.
- Estatísticas e informações resumidas de um deck específico.

### 📢 Avisos
- Estrutura de mural de avisos herdada do template original.
- Pode ser adaptada para avisos relacionados a MTG, como banimentos, novidades de sets ou comunicados do sistema.

---

## Arquitetura do sistema

O projeto segue o padrão **MVC (Model-View-Controller)**:

- **Model:** responsável pelo acesso e manipulação dos dados, localizado em `src/models`.
- **View:** arquivos estáticos em `public/` (HTML, CSS e JavaScript), servidos pelo Express.
- **Controller:** concentra a lógica de negócio e faz a ponte entre Model e View, localizado em `src/controllers`.

As rotas são definidas em `src/routes` e montadas no arquivo principal `app.js`.

### Camadas principais

| Camada | Responsabilidade |
|---|---|
| `public/` | Interface do usuário: páginas HTML, estilos CSS e scripts JavaScript. |
| `src/routes/` | Definição das rotas HTTP da aplicação. |
| `src/controllers/` | Lógica de negócio, validações e orquestração das operações. |
| `src/models/` | Consultas e manipulações no banco de dados. |
| `src/database/` | Configuração de conexão e script SQL de criação das tabelas. |
| `app.js` | Ponto de entrada da aplicação, configuração do Express e middlewares. |

---

## Tecnologias utilizadas

| Camada | Tecnologia |
|---|---|
| Servidor | Node.js + Express |
| Banco de dados | MySQL |
| Driver MySQL | `mysql2` com suporte a Promises |
| Variáveis de ambiente | `dotenv` |
| Frontend | HTML5, CSS3, JavaScript puro |
| Arquitetura | MVC |
| Autenticação | Sessões simples / a evoluir para JWT |

---

## Estrutura de diretórios

```text
pi-projeto_pessoal/
├── public/
│   ├── index.html
│   ├── login.html
│   ├── cadastro.html
│   ├── dashboard.html
│   ├── deck.html
│   ├── perfil.html
│   └── assets/
│       ├── css/
│       ├── js/
│       └── imagens/
├── src/
│   ├── controllers/
│   │   ├── usuarioController.js
│   │   ├── decksController.js
│   │   ├── cardsController.js
│   │   └── dashboardController.js
│   ├── models/
│   │   ├── usuarioModel.js
│   │   ├── deckModel.js
│   │   ├── cartaModel.js
│   │   └── ...
│   ├── routes/
│   │   ├── usuarios.js
│   │   ├── decks.js
│   │   ├── cards.js
│   │   └── dashboard.js
│   └── database/
│       ├── config.js
│       └── script-tabelas.sql
├── app.js
├── package.json
└── README.md
```
## Modelo de dados
O banco de dados principal chama-se mtg_alramac.
O script de criação está em src/database/script-tabelas.sql.

## Tabelas principais
Tabela	   Colunas principais	                                                                     Propósito
cadastro   	id, email, senha, dt_cadastro, status_cadastro         	                                 Armazena credenciais de acesso e status do cadastro.
usuario	   id, nome, fk_cadastro	                                                                  Armazena dados do perfil do usuário, vinculado ao cadastro.
aviso	      id, titulo, descricao, tipo_aviso, fk_usuario	                                          Sistema de avisos/mural. Estrutura herdada do template.
deck	      id, nome, commander, identidade, dt_criacao, fk_usuario	                                 Decks criados pelos usuários.
board	      id, descricao	                                                                           Tipos de board, como Mainboard, Sideboard, Maybeboard e Wishboard.
carta	      id, nome, codigo, cmc, cores, identidade, edhRank, custo_mana, texto, poder, resistencia	Catálogo de cartas de Magic: The Gathering.
deck_carta	fk_deck, fk_carta, fk_board, quantidade	                                                Associação N:N entre decks e cartas, com quantidade por board.
tipo	      id, descricao	                                                                           Tipos de carta, como Criatura, Feitiço, Artefato etc.
tipo_carta	fk_tipo, fk_carta                                                                        	Associação N:N entre cartas e tipos.

Valores iniciais da tabela board
O script popula a tabela board com os valores:
```
Mainboard
Sideboard
Maybeboard
Wishboard
``` 

## Relacionamentos principais
Um usuário possui muitos decks (1:N).
Um deck possui muitas cartas por meio da tabela deck_carta (N:N).
Uma carta pode pertencer a vários tipos por meio da tabela tipo_carta (N:N).
A tabela deck_carta possui chave estrangeira para deck com ON DELETE CASCADE, conforme o script, garantindo integridade referencial.

## API – Rotas e Controllers
👤 Usuário – usuarioController.js
Método	Rota	Ação
POST	/usuarios/autenticar	Realiza login, validando e-mail e senha.
POST	/usuarios/cadastrar	Cria um novo usuário, verificando se o e-mail já existe.
🃏 Decks – decksController.js
Método	Rota	Ação
GET	/decks/usuario/:id	Lista todos os decks de um usuário específico.
GET	/decks/:id	Retorna o detalhe simples de um deck.
GET	/decks/:id/completo	Retorna o detalhe do deck com cartas e validação de acesso.
POST	/decks	Cadastra um novo deck, associando-o a um usuário.
PUT	/decks/:id	Atualiza um deck, verificando se pertence ao usuário.
DELETE	/decks/:id	Remove um deck, com verificação de propriedade.
GET	/decks/:id/cartas	Lista todas as cartas de um deck.
POST	/decks/:id/cartas	Adiciona uma carta ao deck ou incrementa sua quantidade.
DELETE	/decks/:id/cartas/:cartaId	Remove uma carta do deck.
POST	/decks/:id/cartas/lote	Adiciona várias cartas de uma vez ao deck.
🔎 Cartas – cardsController.js
Método	Rota	Ação
GET	/cards/comandantes	Busca cartas que podem ser usadas como comandante, filtrando por nome.
POST	/cards/lote	Verifica a existência de várias cartas no banco a partir de uma lista de nomes.
GET	/cards/buscar	Realiza busca simples por nome, com filtros opcionais e paginação.
GET	/cards/avancada	Executa busca avançada com múltiplos filtros e paginação.
📊 Dashboard – dashboardController.js
Método	Rota	Ação
GET	/dashboard/perfil	Retorna dados agregados para o dashboard do perfil do usuário.
GET	/dashboard/deck/:id	Retorna dados estatísticos ou resumidos de um deck específico.
Fluxo de dados – exemplo
Adicionar carta a um deck
O frontend envia uma requisição POST /decks/:id/cartas com dados como:

json
{
  "cartaId": 123,
  "boardId": 1,
  "quantidade": 1
}
O decksController.adicionarCarta valida se o deck pertence ao usuário autenticado.

O model executa uma operação com INSERT ... ON DUPLICATE KEY UPDATE, somando a quantidade caso a carta já exista naquele board.

A API retorna status 200 ou 201, conforme o resultado.

Esse padrão evita duplicatas e permite atualizar a quantidade de cartas de forma controlada.

## Como executar o projeto
Pré-requisitos
Node.js versão 18 ou superior;

MySQL versão 8 ou superior;

Git.

Passo a passo
Clone o repositório:

bash
``` 
git clone https://github.com/alexandre-rmac/pi-projeto_pessoal.git
cd pi-projeto_pessoal
```

Crie o banco de dados:

Execute o script src/database/script-tabelas.sql no MySQL.
Isso criará o banco mtg_alramac e as tabelas necessárias.
Configure as variáveis de ambiente:
Crie ou renomeie o arquivo .env.example para .env na raiz do projeto com as credenciais do banco:

.env
DB_HOST=localhost
DB_USER=seu_usuario
DB_PASSWORD=sua_senha
DB_DATABASE=mtg_alramac
DB_PORT=3306
Instale as dependências:

bash
```
npm install
```
Execute o build-index e import-cards:
bash
```
npm run build-index
npm run import-cards
```
Inicie o servidor:

bash
```
npm start
```

Acesse no navegador:

O terminal exibirá o endereço local, geralmente http://localhost:3333.

## Guia rápido de uso
Acesse a página inicial.

Cadastre-se com e-mail e senha.

Faça login com suas credenciais.

No dashboard, clique em “Novo Deck”.

Informe o nome do deck e selecione o comandante.

Dentro do deck, utilize a busca de cartas para adicionar cartas ao Mainboard, Sideboard, Maybeboard ou Wishboard.

Visualize as estatísticas do deck no dashboard.

Gerencie seus decks no perfil: edite, remova ou consulte detalhes.

## Segurança e validações
Senhas: devem ser armazenadas com hash, preferencialmente usando bcrypt. Atualmente o script insere a senha de teste em texto plano, o que precisa ser corrigido.

Propriedade de recursos: operações de atualização e remoção de decks verificam se o deck pertence ao usuário autenticado.

Adição de cartas: o uso de ON DUPLICATE KEY UPDATE evita duplicatas e soma quantidades.

Autenticação: recomenda-se evoluir de sessões simples para JWT ou outro mecanismo seguro.

Validação de entrada: recomenda-se validar e-mail, campos obrigatórios e tipos de dados nos controllers ou com bibliotecas como joi ou express-validator.

## Pontos de melhoria e sugestões
Implementar hash de senhas com bcrypt antes de gravar no banco.

Adotar autenticação via JWT para tornar a API mais robusta e demonstrar boas práticas.

Adicionar validações de entrada nos controllers ou com bibliotecas especializadas.

Documentar a API com Swagger/OpenAPI, gerando documentação interativa das rotas.

Implementar testes automatizados com Jest e Supertest para controllers e models.

Padronizar respostas da API, por exemplo:

json
{
  "success": true,
  "data": {},
  "message": "Operação realizada com sucesso"
}
Remover ou adaptar resíduos do template, como a tabela aviso e o mural herdado do web-data-viz.

Utilizar migrations em vez de script SQL manual para evolução do banco.

Separar melhor as responsabilidades, caso os controllers estejam muito extensos.

Adicionar tratamento centralizado de erros no Express.

## Contribuição
Este é um projeto acadêmico, mas sugestões são bem-vindas.
Sinta-se à vontade para abrir issues ou enviar pull requests com melhorias, correções ou sugestões de documentação.

## Licença
Projeto desenvolvido para fins educacionais na SPTech.
Uso livre para fins de estudo e aprendizado.
