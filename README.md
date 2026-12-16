# Catálogo de Moda — Camelli Moda Fashion (CRUD didático: frontend + backend separados)

Projeto de estudo que implementa um CRUD completo (**C**reate, **R**ead, **U**pdate, **D**elete) de peças de moda (`modelo`, `código de barras / EAN`, `referência`, `coleção`).

O objetivo é **pedagógico**: mostrar, com o mínimo de ferramentas possível, como um frontend e um backend separados se comunicam por HTTP/JSON, e como organizar o código em camadas.

**Sem frameworks.** Nada de Laravel, Symfony, React, Vue, jQuery, Bootstrap, Composer ou npm. Apenas Apache, PHP, JavaScript, HTML, CSS e Docker. (O `frontend/package.json` existe só para declarar `type: module` e o script `npm test`; não há dependências para instalar.)

---

## Funcionalidades

* **Cadastro de peças (Create):** Formulário com campos para `Modelo`, `Código de Barras / EAN`, `Referência` e `Coleção`.
* **Listagem e consulta (Read):** Exibição dinâmica das peças cadastradas em tabela organizada com contador de registros.
* **Edição e exclusão (Update / Delete):** Ações diretamente na tabela de peças cadastradas.
* **Feedback de conexão:** Alerta visual na interface caso o servidor backend não esteja em execução.

---

## Tecnologias Utilizadas

* **Frontend:** HTML5, CSS3, JavaScript (ES Modules)
* **Backend:** PHP (arquitetura em camadas, API REST retornando JSON)
* **Servidor Web & Infraestrutura:** Apache, Docker e Docker Compose

---
## Capturas de Tela

![Cadastro](camelli.png)
---

## Como Executar o Projeto

### 1. Subir o ambiente com Docker
Na raiz do projeto, execute:

```bash
docker compose up -d

---

