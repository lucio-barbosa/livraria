# 📚 Livraria API - Django REST Framework

## 🏗️ Arquitetura da Aplicação

<p align="center">
    <img src="docs/imagens/arquitetura_livraria_api.png" alt="Arquitetura Livraria API" width="1000">
</p>

## 📖 Sobre o Projeto

A Livraria API é uma aplicação desenvolvida com Python, Django e Django REST Framework para gerenciamento de livros através de uma API REST.

O projeto permite cadastrar, consultar, atualizar e excluir livros, servindo como estudo prático de desenvolvimento backend com Django e construção de APIs RESTful.

---

## 🚀 Tecnologias Utilizadas

* Python 3
* Django
* Django REST Framework
* SQLite
* Git
* GitHub
* VS Code

---

## 📂 Estrutura do Projeto

```text
livraria/
│
├── biblioteca/
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
├── livros/
│   ├── api/
│   │   ├── serializers.py
│   │   ├── viewsets.py
│   │   └── urls.py
│   │
│   ├── migrations/
│   ├── models.py
│   ├── admin.py
│   ├── views.py
│   └── tests.py
│
├── manage.py
├── requirements.txt
├── .gitignore
└── README.md
```

---

## 📚 Modelo de Dados

A aplicação possui uma entidade principal chamada **Livro**.

### Campos

| Campo             | Tipo    |
| ----------------- | ------- |
| Título            | Texto   |
| Autor             | Texto   |
| Ano de Lançamento | Inteiro |
| Estado            | Texto   |
| Páginas           | Inteiro |
| Editora           | Texto   |

---

## ⚙️ Funcionalidades

✅ Cadastro de livros

✅ Listagem de livros

✅ Consulta de livro por ID

✅ Atualização de livros

✅ Exclusão de livros

✅ API REST com Django REST Framework

---

## 🔗 Endpoints

### Listar Livros

```http
GET /livros/
```

### Consultar Livro

```http
GET /livros/{id}/
```

### Criar Livro

```http
POST /livros/
```

Exemplo:

```json
{
    "titulo": "Steve Jobs",
    "autor": "Walter Isaacson",
    "ano_lancamento": 2011,
    "estado": "Novo",
    "paginas": 656,
    "editora": "Companhia das Letras"
}
```

### Atualizar Livro

```http
PUT /livros/{id}/
```

### Excluir Livro

```http
DELETE /livros/{id}/
```

---

## 🖥️ Como Executar o Projeto

### 1. Clonar o Repositório

```bash
git clone https://github.com/seu-usuario/django-rest-livraria.git
```

### 2. Entrar na Pasta

```bash
cd django-rest-livraria
```

### 3. Criar Ambiente Virtual

```bash
python -m venv venv
```

### 4. Ativar Ambiente Virtual

Windows:

```bash
venv\Scripts\activate
```

Linux:

```bash
source venv/bin/activate
```

### 5. Instalar Dependências

```bash
pip install -r requirements.txt
```

### 6. Executar Migrações

```bash
python manage.py makemigrations
python manage.py migrate
```

### 7. Iniciar o Servidor

```bash
python manage.py runserver
```

---

## 🎯 Objetivos de Aprendizagem

Este projeto foi desenvolvido para praticar:

* Desenvolvimento Backend com Python
* Framework Django
* Django REST Framework
* Modelagem de Dados
* APIs RESTful
* CRUD Completo
* Versionamento com Git e GitHub

---

## 📈 Melhorias Futuras

* Autenticação JWT
* Documentação Swagger
* PostgreSQL
* Docker
* Testes Automatizados
* Deploy em Produção
* Paginação de Resultados
* Filtros e Pesquisa

---

## 👨‍💻 Autor

**Lúcio Fábio Barbosa de Lima**

Estudante de Análise e Desenvolvimento de Sistemas.

Focado em Engenharia de Dados, Desenvolvimento Backend e Inteligência Artificial.

GitHub: https://github.com/lucio-barbosa
