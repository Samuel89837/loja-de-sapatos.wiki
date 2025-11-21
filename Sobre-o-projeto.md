 Sobre o Projeto – Loja Online
A aplicação Loja Online é um sistema desenvolvido em Python, totalmente baseado em consola, que permite:

Gestão de produtos, categorias e stock (Admin)
Sistema de carrinho de compras (Cliente)
Sistema de encomendas
Notificações de novos pedidos (Admin)
Histórico de alterações aos produtos
Base de dados SQLite gerida com scripts SQL

Este projeto implementa operações CRUD, conforme exigido no enunciado do TP2 :contentReference[oaicite:2]{index=2}.

---

Objetivos principais
Criar uma aplicação modular em Python
Utilizar uma base de dados SQLite estruturada
Documentar o código fonte
Utilizar Git com ramos, merges e commits frequentes
Criar uma Wiki conforme o guia da UC :contentReference[oaicite:3]{index=3}

---


 Funcionalidades Implementadas:

 Cliente
Ver catálogo
Filtrar produtos
Procurar produtos
Ver detalhes
Ver produtos por categoria
Ver produtos relacionados
Adicionar ao carrinho
Alterar/remover quantidades
Finalizar compra


 Administrador
Login com credenciais fixas
CRUD completo de produtos
Adicionar categorias
Ver notificações de encomendas
Ativar/desativar produtos
Histórico de alterações
Ver total do stock
Ver vendas diárias
Gerir utilizadores

---


 Arquitetura Geral
main.py – Entrada do programa
admin.py – Lógica do administrador
cliente.py – Lógica do cliente
db.py – Conexão à base de dados
int.py – Importação inicial do SQL
/database/database.sql – Criação da BD
/database/database.db – Base de dados gerada