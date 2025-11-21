
A base de dados SQLite está estruturada com várias tabelas relacionadas, responsáveis por guardar toda a informação da loja, dos produtos, dos utilizadores, das encomendas e do carrinho.

---

## Tabela: utilizadores

Guarda a informação dos utilizadores registados no sistema.

**colunas:**
- id – Identificador único (PRIMARY KEY)
- nome – Nome do utilizador
- email – Email único do utilizador
- password – Palavra-passe

**Objetivo:**  
Gerir contas básicas dos clientes e dos administradores.

---

## Tabela: categorias

Guarda as categorias dos produtos.

**Colunas:**
- id – Identificador único (PRIMARY KEY)
- nome – Nome da categoria (único)
- descricao – Descrição da categoria
- criado_em – Data de criação

**Objetivo:**  
Permitir que os produtos sejam organizados por categorias.

---

## Tabela: produtos

Contém toda a informação dos produtos da loja.

**Colunas:**
- id – Identificador único (PRIMARY KEY)
- titulo – Nome do produto
- descricao – Descrição do produto
- preco_cents – Preço em cêntimos (ex.: 4999 = 49,99€)
- moeda – Moeda (EUR €)
- ativo – Indica se o produto está ativo ou desativado
- stock – Quantidade em stock
- categoria_id – Categoria a que pertence
- criado_em – Data de criação
- atualizado_em – Data da última atualização

**Relações:**
- FOREIGN KEY (categoria_id) → categorias(id)

**Objetivo:**  
Guarda todos os detalhes dos produtos disponíveis para compra.

---

## Trigger: trg_produtos_update

Executa automaticamente sempre que ocorre um UPDATE na tabela produtos.

**Função:**  
Atualiza automaticamente o campo `atualizado_em` com a data/hora atual.

---

## Tabela: imagens_produtos

Guarda imagens associadas a cada produto.

**Campos:**
- id – Identificador único (PRIMARY KEY)
- produto_id – Produto a que a imagem pertence
- url – Link da imagem
- alt – Texto alternativo (descrição)
- principal – Indica se é a imagem principal 
- criado_em – Data de criação

**Relações:**
- FOREIGN KEY (produto_id) → produtos(id) ON DELETE CASCADE

**Objetivo:**  
Permitir guardar várias imagens para cada produto.  
Se o produto for eliminado, todas as imagens são removidas.

---

## Tabela: itens_carrinho

Produtos que o utilizador colocou no carrinho.

**Colunas:**
- id – Identificador único (PRIMARY KEY)
- utilizador_id – Utilizador dono do carrinho
- produto_id – Produto no carrinho
- quantidade – Quantidade escolhida
- adicionado_em – Data e hora da adição

**Restrições:**
- UNIQUE (utilizador_id, produto_id) → impede duplicados no carrinho
- CHECK quantidade > 0

**Relações:**
- FOREIGN KEY (utilizador_id) → utilizadores(id) ON DELETE CASCADE
- FOREIGN KEY (produto_id) → produtos(id) ON DELETE CASCADE

**Objetivo:**  
Gerir os itens temporários que o cliente pretende comprar.

---

## Tabela: encomendas

Regista encomendas finalizadas pelo cliente.

**Colunas:**
- id – Identificador único (PRIMARY KEY)
- utilizador_id – Cliente que fez a compra
- estado – Estado da encomenda 
- total_cents – Valor total
- moeda – Moeda usada
- nome_envio – Nome do destinatário
- morada_envio – Morada de envio
- telefone_contacto – Telefone do cliente
- criado_em – Data da criação
- atualizado_em – Última alteração

**Relações:**
- FOREIGN KEY (utilizador_id) → utilizadores(id)

**Objetivo:**  
Guardar todas as encomendas realizadas pelos clientes.

---

## Trigger: trg_encomendas_update

Atualiza automaticamente o campo atualizado_em sempre que a encomenda é modificada.

---

## Tabela: itens_encomenda

Itens individuais associados a cada encomenda.

**Colunas:**
- id – Identificador único (PRIMARY KEY)
- encomenda_id – Encomenda a que pertence
- produto_id – Produto comprado
- quantidade – Quantidade comprada
- preco_unit_cents – Preço do produto na altura da compra

**Relações:**
- FOREIGN KEY (encomenda_id) → encomendas(id) ON DELETE CASCADE
- FOREIGN KEY (produto_id) → produtos(id) ON DELETE SET NULL

**Objetivo:**  
Descrever os produtos incluídos numa encomenda, guardando o preço da altura da compra.

---

## Tabela: notificacoes

Guarda notificações enviadas ao utilizador.

**Colunas:**
- id – Identificador único (PRIMARY KEY)
- utilizador_id – Utilizador que recebe a notificação
- tipo – Tipo da notificação
- conteudo – Texto da notificação
- lida – Indica se foi lida 
- criado_em – Data de criação

**Relações:**
- FOREIGN KEY (utilizador_id) → utilizadores(id) ON DELETE CASCADE

**Objetivo:**  
Avisar o cliente ou o administrador sobre acontecimentos importantes.

---

## Tabela: historico_produtos

Regista alterações feitas aos produtos.

**Colunas:**
- id – Identificador único (PRIMARY KEY)
- produto_id – Produto alterado
- acao – Descrição da ação (ex.: alteração de preço)
- alterado_por – Utilizador (administrador) que fez a alteração
- valores_antigos – Valores antigos antes da alteração
- valores_novos – Valores novos após a alteração
- criado_em – Data e hora da alteração

**Relações:**
- FOREIGN KEY (produto_id) → produtos(id) ON DELETE SET NULL
- FOREIGN KEY (alterado_por) → utilizadores(id) ON DELETE SET NULL

**Objetivo:**  
Manter um log de todas as alterações feitas no painel do Administrador.

---

## Tabela: configuracoes

Tabela para guardar as configurações.

**Colunas:**
- chave – Identificador da configuração (PRIMARY KEY)
- valor – Valor da configuração

**Objetivo:**  
Guardar definições globais como “modo manutenção” e “itens por página”.
