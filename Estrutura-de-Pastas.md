
 Estrutura de Pastas
```
loja-de-sapatos/
│
├── src/
│   ├── main.py            # Menu principal 
│   ├── admin.py           # Funcionalidades do Administrador
│   ├── cliente.py         # Funcionalidades do Cliente
│   ├── db.py              # Módulo de ligação à base de dados SQLite
│   └── int.py             # Script para importar a base de dados a partir do SQL
│
├── database/
│   ├── database.sql        # Script SQL completo com tabelas, inserts e triggers
│   └── database.db         # Base de dados SQLite gerada automaticamente
│
├── README.md               # Descrição geral do projeto 
└── wiki/                   # Conteúdo da Wiki do projeto