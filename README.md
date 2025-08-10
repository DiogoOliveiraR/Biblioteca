# 📚 Sistema de Biblioteca

Projeto de banco de dados relacional para gerenciamento de uma biblioteca, com controle de livros, usuários e empréstimos.

---

## 🧾 Descrição

Este projeto simula o sistema de uma biblioteca, permitindo:

- Cadastro de livros, autores e categorias
- Registro de usuários
- Controle de empréstimos e devoluções de livros

---

## 🛠️ Tecnologias Utilizadas

- MySQL
- MySQL Workbench
- SQL

---

## 🗂️ Estrutura do Banco de Dados

### Tabelas principais:
- `Usuario`
- `Livro`
- `Autor`
- `Categoria`
- `Livro_Autor` (relacionamento N:N)
- `Emprestimo`

### Relacionamentos:
- Um livro pode ter vários autores
- Um usuário pode pegar vários livros
- Um livro pertence a uma única categoria

---

## 📁 Como usar

1. **Clone o repositório:**
```bash
git clone https://github.com/seu-usuario/sistema-biblioteca.git
