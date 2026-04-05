# Trilha Python DIO

Repositório com os exercícios e desafios do bootcamp de Python da [Digital Innovation One (DIO)](https://www.dio.me/), cobrindo desde fundamentos até desenvolvimento de APIs assíncronas.

## Estrutura do Repositório

```
trilha-python-dio/
├── 00 - Fundamentos/
├── 01 - Estrutura de dados/
├── 02 - Programação Orientada a Objetos/
├── 03 - Decoradores, Iteradores e Geradores/
├── 04 - Data e hora/
├── 05 - Manipulação de arquivos/
├── 06 - Gerenciamento de pacotes e boas práticas/
├── 07 - Banco de dados/
├── 11 - Desenvolvimento de APIs com Flask/
├── 12 - Desenvolvimento fullstack com Django/
└── 13 - APIs Assíncronas com FastAPI/
```

---

## Módulos

### 00 - Fundamentos

Introdução à linguagem Python: sintaxe básica, tipos de dados, operadores e estruturas de controle.

| Arquivo | Conteúdo |
|---|---|
| `primeiro_programa.py` | Hello World e primeiros prints |
| `print_input.py` | Entrada e saída de dados |
| `tipos_de_dados.py` | int, float, str, bool |
| `variaveis_constantes.py` | Variáveis e constantes |
| `operadores_aritmeticos.py` | +, -, *, /, //, %, ** |
| `operadores_atribuicao.py` | =, +=, -=, *=, /= ... |
| `operadores_comparacao.py` | ==, !=, <, >, <=, >= |
| `operadores_logicos.py` | and, or, not |
| `operadores_identidade.py` | is, is not |
| `operadores_associacao.py` | in, not in |
| `estruturas_condicionais.py` | if / elif / else |
| `estrutura_condicional_aninhada.py` | Condicionais aninhadas |
| `estrutura_condicional_ternaria.py` | Expressão ternária |
| `estrutura_repeticao_for.py` | Laço for |
| `estrutura_repeticao_while.py` | Laço while |
| `estrutura_repeticao_break.py` | break e continue |
| `identacao_blocos.py` | Indentação e blocos de código |
| `convertendo_tipos.py` | int(), str(), float(), bool() |
| `string_1.py` ~ `string_4.py` | Manipulação de strings e métodos |
| `desafio.py` | Desafio do módulo |

---

### 01 - Estrutura de Dados

Principais estruturas de dados nativas do Python e funções.

#### Listas

Declaração, acesso, fatiamento, compreensão de listas e métodos: `append`, `clear`, `copy`, `count`, `extend`, `index`, `pop`, `remove`, `reverse`, `sort`, `len`, `sorted`.

#### Tuplas

Declaração, acesso, índices negativos, fatiamento, iteração e métodos: `count`, `index`, `len`.

#### Conjuntos (Sets)

Declaração, iteração, operações: `union`, `intersection`, `difference`, `symmetric_difference`, `issubset`, `issuperset`, `isdisjoint`. Métodos: `add`, `clear`, `copy`, `discard`, `pop`, `remove`.

#### Dicionários

Declaração, acesso, dicionários aninhados, iteração e métodos: `clear`, `copy`, `fromkeys`, `get`, `items`, `keys`, `pop`, `popitem`, `setdefault`, `update`, `values`.

#### Funções

| Arquivo | Conteúdo |
|---|---|
| `00_primeira_funcao.py` | Definição e chamada de funções |
| `01_retorno_da_funcao.py` | Valores de retorno |
| `02_argumentos_nomeados.py` | Argumentos nomeados (keyword args) |
| `03_args_kwargs.py` | *args e **kwargs |
| `04_parametros_somente_por_posicao.py` | Parâmetros positional-only |
| `05_parametros_somente_por_nome.py` | Parâmetros keyword-only |
| `06_objetos_de_primeira_classe.py` | Funções como objetos de primeira classe |
| `07_escopo_local_e_global.py` | Escopo local e global |

---

### 02 - Programação Orientada a Objetos

Conceitos fundamentais de POO em Python.

| Subpasta | Conteúdo |
|---|---|
| `02 - Classes e Objetos` | Atributos e métodos — desafio bicicletaria |
| `03 - Construtores e destrutores` | `__init__` e `__del__` |
| `04 - Herança` | Herança simples e múltipla |
| `05 - Encapsulamento` | Atributos privados e decorador `@property` |
| `06 - Polimorfismo` | Sobrescrita de métodos |
| `07 - Atributos de classe ou instância` | Diferença entre atributos de classe e instância |
| `08 - Métodos de classe e métodos estáticos` | `@classmethod` e `@staticmethod` |
| `09 - Classes abstratas` | Módulo `abc`, classes e métodos abstratos |
| `10 - desafio` | Desafio v1 e v2 |

---

### 03 - Decoradores, Iteradores e Geradores

| Arquivo | Conteúdo |
|---|---|
| `1_passagem_param.py` | Passagem de parâmetros em funções |
| `2_funcao_interna.py` | Funções aninhadas (closures) |
| `3_retorna_funcao.py` | Funções que retornam funções |
| `4_primeiro_decorador.py` | Implementação básica de decorador |
| `4.1_primeiro_decorador_acucar_sintax.py` | Açúcar sintático com `@decorator` |
| `5_decorador_com_argumentos.py` | Decoradores parametrizados |
| `5.1_decorador_introspeccao.py` | Introspecção de decoradores (`functools.wraps`) |
| `5.1_decorador_retorna_valor_func_decorada.py` | Decoradores que preservam o retorno |
| `6_iteradores.py` | Protocolo de iteração (`__iter__`, `__next__`) |
| `7_geradores.py` | Funções geradoras com `yield` |

---

### 04 - Data e Hora

| Arquivo | Conteúdo |
|---|---|
| `1_datetime.py` | Módulo `datetime` — datas e horários |
| `2_timedelta.py` | Aritmética de datas com `timedelta` |
| `3_strftime_strptime.py` | Formatação e parsing de datas |
| `4_pytz.py` | Fusos horários com `pytz` |
| `5_timezone.py` | Fusos horários nativos (`zoneinfo`) |

---

### 05 - Manipulação de Arquivos

| Arquivo | Conteúdo |
|---|---|
| `1_operacao_leitura.py` | Leitura de arquivos (`read`, `readline`, `readlines`) |
| `2_operacao_escrita.py` | Escrita em arquivos |
| `3_os_shutil.py` | Gerenciamento de arquivos e diretórios com `os` e `shutil` |
| `4_tratamento_erro.py` | Tratamento de erros com `try/except` |
| `5_boas_praticas.py` | Boas práticas — uso do `with` statement |
| `6_csv.py` | Leitura e escrita de arquivos CSV |

---

### 06 - Gerenciamento de Pacotes e Boas Práticas

- Estilo de código e PEP 8
- Ambientes virtuais (`venv`)
- Gerenciamento de dependências com `pip`
- Organização de projetos Python

---

### 07 - Banco de Dados

| Arquivo | Conteúdo |
|---|---|
| `01_dbapi.py` | DB-API 2.0 com SQLite — criação de tabelas e inserção |
| `02_injecao_sql.py` | Vulnerabilidades de SQL Injection e prevenção |
| `03_transacao.py` | Transações (`COMMIT`, `ROLLBACK`) |

**Desafio v1 e v2** — Sistema bancário com arquitetura em camadas:

```
desafio/
├── bd.py       # Camada de acesso ao banco
├── dominio.py  # Modelos de domínio
├── servico.py  # Regras de negócio
└── main.py     # Ponto de entrada
```

---

### 11 - Desenvolvimento de APIs com Flask

API REST bancária utilizando Flask com documentação OpenAPI automática.

**Stack:** Flask · SQLAlchemy · Alembic · Marshmallow · Flask-Bcrypt · APISpec

```
desafio/src/
├── app.py
├── config.py
├── controllers/   # Rotas (account, user)
├── models/        # Modelos ORM (account, user)
├── services/      # Regras de negócio
├── views/         # Serialização de requisição/resposta
└── migrations/    # Migrações com Alembic
```

---

### 12 - Desenvolvimento Fullstack com Django

Dois projetos Django com arquitetura MTV (Model-Template-View).

**desafio/** — Aplicativo de flashcards:
- App `cards` com modelos, views, formulários e templates

**mysite/** — Projeto multi-app:

| App | Funcionalidade |
|---|---|
| `accounts` | Autenticação e gerenciamento de usuários |
| `contacts` | CRUD de contatos com formulários |
| `polls` | Sistema de enquetes com modelos `Question` e `Choice` |

---

### 13 - APIs Assíncronas com FastAPI

Dois projetos com FastAPI, SQLAlchemy assíncrono, Alembic e autenticação JWT.

**desafio/** — API Bancária:
- Cadastro de contas
- Depósitos e saques
- Extrato de transações
- Autenticação JWT

**dio-blog/** — API de Blog:
- CRUD de posts
- Autenticação JWT
- Testes de integração completos

**Stack:** FastAPI · SQLAlchemy (async) · Alembic · Pydantic · JWT · Pytest

```
src/
├── main.py
├── config.py
├── database.py
├── security.py
├── exceptions.py
├── controllers/   # Definição das rotas
├── models/        # Modelos SQLAlchemy
├── schemas/       # Schemas Pydantic
├── services/      # Lógica de negócio
└── views/         # Endpoints FastAPI
```

---

## Tecnologias Utilizadas

- **Linguagem:** Python 3
- **Web Frameworks:** Flask · Django · FastAPI
- **ORM:** SQLAlchemy · Django ORM
- **Banco de dados:** SQLite
- **Migrações:** Alembic
- **Autenticação:** JWT
- **Validação:** Pydantic · Marshmallow
- **Testes:** Pytest
- **Documentação de API:** OpenAPI / Swagger (automático via FastAPI e APISpec)
