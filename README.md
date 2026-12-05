# A3 - Termoterapia

Sistema web para apoio à decisão clínica em termoterapia e auxílio aos pacientes no autocuidado, conectado ao projeto desenvolvido na UC de Usabilidade e estruturado em uma arquitetura em multicamadas (Front-end + API REST + Banco de Dados).

---

## Participantes

* Artur Araújo
* Davi de Assis
* Lucas Riazzi
* Luiz Andre
* Maria Luiza
* Stéfany Santana

---

## Propósito da API

A API REST do sistema tem como objetivo centralizar a lógica de negócio, validar requisições e persistir os dados da aplicação de apoio à termoterapia. Ela permite o gerenciamento completo de usuários (pacientes e fisioterapeutas), a consulta de condições clínicas e recursos terapêuticos (calor e frio), o vínculo entre condições e recursos recomendados, além do registro, consulta, atualização e exclusão de sessões de tratamento.

---

## Tecnologias Utilizadas

* **Front-end:** HTML5, CSS3 e JavaScript
* **Back-end (API):** Python e FastAPI (com Uvicorn e Pydantic)
* **Documentação da API:** Swagger UI (OpenAPI)
* **Banco de Dados:** MySQL

---

## Arquitetura em Multicamadas

O projeto foi estruturado separando responsabilidades em camadas distintas:

1. **Camada de Apresentação:** Interface web desenvolvida em HTML5, CSS3 e JavaScript puro, dividida nas visões de paciente e fisioterapeuta para consulta de recursos e acompanhamento terapêutico.
2. **Camada de Aplicação:** Rotas REST construídas em FastAPI responsáveis por receber requisições HTTP, validar payloads de entrada/saída com Pydantic e retornar os códigos de status HTTP adequados.
3. **Camada de Dados:** Banco MySQL que armazena de forma persistente usuários, condições clínicas, recursos de termoterapia, associações entre condições/recursos e registros de tratamentos.

---

## Documentação Interativa (Swagger)

A documentação completa da API, contendo todos os endpoints, parâmetros esperados e esquemas de resposta, pode ser acessada via Swagger UI após iniciar o servidor:

* **Swagger UI:** `http://127.0.0.1:8000/docs`

---

## Modo de Execução

### 1. Pré-requisitos
* Python 3.10 ou superior instalado
* Servidor MySQL ativo localmente

### 2. Configuração do Banco de Dados
1. Acesse o seu servidor MySQL e importe o banco de dados disponível no repositório.
2. Verifique as credenciais de conexão (host, usuário, senha e nome do banco) no arquivo de configuração da API.

### 3. Instalação e Execução da API
```bash
# Clone o repositório
git clone [https://github.com/a3unibh2026/A3-Termoterapia](https://github.com/a3unibh2026/A3-Termoterapia.git)

# Crie e ative o ambiente virtual (Windows / PowerShell)
python -m venv venv
.\venv\Scripts\Activate.ps1

# Instale as dependências
pip install fastapi uvicorn pymysql pydantic

# Inicie o servidor FastAPI
python -m uvicorn main:app --reload
