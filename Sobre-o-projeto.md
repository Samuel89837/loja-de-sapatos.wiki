# Sobre o Projeto – Loja Online

A Loja Online é uma aplicação desenvolvida em Python, totalmente baseada em consola, que utiliza uma base de dados SQLite para gerir toda a informação da loja.

O sistema foi criado no âmbito da unidade curricular Ambientes de Desenvolvimento Colaborativo e implementa funcionalidades na perspetiva do Cliente e na do Administrador.

---

## Objetivos Principais:

- Criar um site em Python  
- Utilizar uma base de dados SQLite estruturada  
- Documentar o código-fonte com boas práticas  
- Utilizar Git com ramos, merges e commits frequentes  
- Criar uma Wiki completa  

---

## Funcionalidades Implementadas:

### Cliente:

- Ver catálogo  
- Filtrar produtos por preço  
- Procurar produtos pelo nome  
- Ver detalhes dos produtos  
- Ver produtos por categoria  
- Ver produtos relacionados  
- Adicionar produtos ao carrinho  
- Alterar ou remover quantidades no carrinho  
- Ver total do carrinho  
- Finalizar a compra  

---

### Administrador:

- Login com credenciais predefinidas  
- Criar, remover, editar produtos 
- Adicionar categorias  
- Ativar ou desativar produtos  
- Ver notificações de encomendas pendentes  
- Consultar histórico de alterações  
- Ver total de stock  
- Ver vendas diárias  
- Gerir utilizadores registados  

---

## Arquitetura Geral do Projeto:

A aplicação está dividida em vários módulos Python para facilitar a organização e manutenção:

- **main.py** – Menu principal
- **admin.py** – Funcionalidades do Administrador  
- **cliente.py** – Funcionalidades do Cliente  
- **db.py** – Ligação à base de dados SQLite  
- **int.py** – Importar a base de dados a partir do ficheiro SQL  
- **/database/database.sql** – Script SQL completo com tabelas, chaves e triggers  
- **/database/database.db** – Base de dados final gerada a partir do script  

---

## Resumo:

Este projeto representa um sistema funcional de gestão de loja online, totalmente baseado em consola, com organização modular, documentação completa e suporte persistente de base de dados.