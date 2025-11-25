# 🚀 Projeto Fullstack: PHPixie API REST + Django Frontend

# 📖 Descrição

 * Aplicação fullstack composta por:
 * Backend: API REST construída com PHPixie, fornecendo endpoints para CRUD e lógica de negócio.
 * Frontend: Interface web em Django, consumindo a API para exibir e manipular dados.
 * O projeto demonstra a integração entre PHPixie e Django, utilizando comunicação via REST API.

# 🛠 Tecnologias Utilizadas

## Backend (PHPixie)
 * PHP >= 7.4 (nao funciona em demais versões mais atualizadas)
 * PHPixie Framework
 * Banco de dados: MySQL / PostgreSQL
 * Composer para gerenciamento de dependências
 * Frontend (Django)
 * Python >= 3.10
 * Django >= 4.2
 * Django REST Framework
 * Requests / Axios ou Fetch API para consumir a API

# ⚙️ Requisitos

* PHP >= 7.4 (foi utilizado xamp 7 alguma coisa para rodar)
* Composer
* Banco de dados PostgreSQL

# Backend (PHPixie)

* 1 . Navegue até o diretório do backend:

## Instale as dependências:
* 2 . composer install
* 3 . Configure o banco de dados (config/database.php):

* return 
  *  'default' => 'mysql',
  *  'connections' => [
   * 'mysql' => [
    * 'host' => 'localhost',
    * 'database' => 'nome_do_banco',
     *  'username' => 'usuario',
     *  'password' => 'senha',
 
# 4. Execute o servidor:

* php -S localhost:8000 -t web (web não pubic não irá funcionar é a mesma coisa ou mude o nome da pasta para public )

# Frontend (Django)
* 1 . Crie e ative o ambiente virtual:
* 2 . pip install -r requirements


# Dica recomendo usar Docker foi utilizado Xamp por proposito de facilidade pelo tempo dado.
* Trabalho de faculdade 



