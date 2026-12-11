# Gabriel Roberto Ribeiro de Souza

Sou de Rio Verde (GO), estudante de Engenharia de Software na UniRV, a caminho do 3º período, e técnico em Desenvolvimento de Sistemas pelo SENAI.<br>
Construo APIs e serviços backend em Java para organizar regras de negócio e dados, como no AgroFlow.<br>
Minha experiência com suporte técnico e atendimento a usuários me ensinou a investigar problemas pelo contexto de quem usa; busco minha primeira oportunidade em backend (estágio, trainee ou júnior).

## Projetos em destaque

### [AgroFlow](https://github.com/gabrielrrsouza-pixel27/AgroFlow)

Uma aplicação de gestão agrícola para organizar fazendas, talhões, safras, despesas, colheitas e estoque. A API valida operações e separa os dados por produtor.

- **Decisão em código:** as mutações de um produtor adquirem um bloqueio no PostgreSQL antes de ler saldos, evitando que movimentações concorrentes validem o estoque contra o mesmo valor antigo.
- [Como o bloqueio e as transações funcionam](https://github.com/gabrielrrsouza-pixel27/AgroFlow/blob/main/backend/src/main/java/com/agroflow/gestao/GestaoService.java)
- [Como executar localmente e testar a API](https://github.com/gabrielrrsouza-pixel27/AgroFlow#executar-localmente)

### [Jarvis](https://github.com/gabrielrrsouza-pixel27/Jarvis)

Projeto de assistente pessoal modular em fase de fundação. O código público já inclui configuração tipada e logs estruturados com redação de segredos; ainda não é um assistente completo pronto para uso.

- [Configuração tipada com Pydantic Settings](https://github.com/gabrielrrsouza-pixel27/Jarvis/blob/main/src/jarvis/config.py)
- [Processamento dos logs estruturados](https://github.com/gabrielrrsouza-pixel27/Jarvis/blob/main/src/jarvis/logging.py)

## Tecnologias

Java 21, Spring Boot, REST, JWT, PostgreSQL, Flyway, Docker Compose, React e TypeScript. Python 3.12+ é uma tecnologia que estudo e aplico na fundação do Jarvis.

## Contato profissional

[E-mail acadêmico](mailto:gabriel.r.r.souza@academico.unirv.edu.br) — endereço publicado no [`pyproject.toml` do Jarvis](https://github.com/gabrielrrsouza-pixel27/Jarvis/blob/main/pyproject.toml).
