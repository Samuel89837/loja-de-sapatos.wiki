## Requisitos

Para desenvolver e executar o projeto é necessário instalar o seguinte software.

### Software obrigatório
- Python 3.10 ou superior  
- Visual Studio Code  
- Git  

### Extensões recomendadas para o VS Code
- Python  
- SQLite Viewer  
- GitHub Pull Requests & Issues  
- GitHub Markdown Preview  
- markdownlint  

Estas extensões facilitam o desenvolvimento, inspeção da base de dados.

---

## Obter o Projeto

Para obter uma cópia local do repositório, utilizar o seguinte comando:



git clone https://github.com/Samuel89837/loja-de-sapatos.git


---

## Criar a Base de Dados

A base de dados da aplicação é gerada automaticamente a partir do ficheiro `database.sql`.

Para criar o ficheiro `database.db`, executar o seguinte comando:



python src/int_db.py


Após a execução será criado o ficheiro:



database/database.db


Se tiver a extensão SQLite Viewer instalada, pode abrir o ficheiro diretamente no VS Code para consultar as tabelas.

---

## Executar a Aplicação

Com a base de dados criada, iniciar a aplicação através do comando:



python src/main.py


Será apresentado o menu principal da aplicação, onde é possível escolher entre:

- Modo Cliente  
- Modo Administrador 