<p align="center">
  <img src="./assets/banner.svg" width="100%" alt="Gabriel Roberto Ribeiro de Souza — backend Java, APIs e regras de negócio">
</p>

<p align="center">
  <a href="#sobre-mim">Sobre</a> ·
  <a href="#projetos-em-destaque">Projetos</a> ·
  <a href="#tecnologias">Tecnologias</a> ·
  <a href="#contato">Contato</a>
</p>

## Sobre mim

Sou de Rio Verde (GO), estudante de Engenharia de Software na UniRV, a caminho do 3º período, e técnico em Desenvolvimento de Sistemas pelo SENAI.

Meu foco é backend Java: construo APIs para organizar regras de negócio e dados, como no AgroFlow. A experiência com suporte técnico e atendimento a usuários me ensinou a investigar o problema a partir de quem usa.

Busco minha primeira oportunidade em desenvolvimento, com interesse em estágio, trainee ou posição júnior de backend.

---

## Projetos em destaque

### 01 · [AgroFlow](https://github.com/gabrielrrsouza-pixel27/AgroFlow)

**Problema que resolve** — organiza fazendas, talhões, safras, despesas, colheitas e estoque para produtores e operadores agrícolas.

**Decisão técnica** — as mutações de um produtor são serializadas no PostgreSQL antes da leitura de saldos. O `SELECT ... FOR UPDATE` evita que duas saídas concorrentes aprovem o estoque usando o mesmo saldo antigo.

[Abrir o repositório](https://github.com/gabrielrrsouza-pixel27/AgroFlow) · [Ver a implementação do bloqueio](https://github.com/gabrielrrsouza-pixel27/AgroFlow/blob/main/backend/src/main/java/com/agroflow/gestao/GestaoService.java) · [Executar e testar](https://github.com/gabrielrrsouza-pixel27/AgroFlow#executar-localmente)

### 02 · [Jarvis](https://github.com/gabrielrrsouza-pixel27/Jarvis)

**Objetivo** — servir de base para um assistente pessoal modular. O repositório está na fase 0: já tem configuração tipada e logs estruturados com redação de segredos, mas ainda não é um assistente completo.

[Ver a configuração com Pydantic Settings](https://github.com/gabrielrrsouza-pixel27/Jarvis/blob/main/src/jarvis/config.py) · [Ver a redação de segredos nos logs](https://github.com/gabrielrrsouza-pixel27/Jarvis/blob/main/src/jarvis/logging.py)

---

## Tecnologias

`Java 21` · `Spring Boot 3.5.12` · `REST/JWT` · `PostgreSQL/Flyway` · `Docker Compose` · `React/TypeScript`

Python 3.12+ é uma tecnologia que estudo e aplico na fundação do Jarvis.

## Contato

[E-mail acadêmico](mailto:gabriel.r.r.souza@academico.unirv.edu.br)
