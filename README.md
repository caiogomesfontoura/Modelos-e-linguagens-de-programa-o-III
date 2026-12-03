# Cadastro de Clientes

> Sistema web em Spring Boot para cadastrar, listar, alterar e excluir clientes, pensado para pequenos comércios e prestadores de serviço.

![Java](https://img.shields.io/badge/Java-17%2B-orange)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.1.2-brightgreen)
![MySQL](https://img.shields.io/badge/MySQL-8.0%20(Docker)-blue)

## Sobre o projeto

- **O que é:** um sistema web de cadastro de clientes que permite listar, incluir, alterar e excluir clientes pelo navegador. Os dados ficam gravados em um banco MySQL, e o nome do cliente é validado antes de ser salvo: é obrigatório, precisa ter pelo menos 3 letras e não pode ter números.
- **Para quem:** pequenos comércios e prestadores de serviço que precisam manter uma lista simples e organizada dos seus clientes.
- **Por que foi feito:** trabalho do 2º bimestre de Modelos e Linguagem de Programação III, Multivix Vitória, 2026/2.

## Equipe

| Integrante | Parte desenvolvida | O que fez |
| --- | --- | --- |
| Caio Gomes | dados (entidade e repositório) | Criou a entidade `Cliente`, o `ClienteRepository` e o MySQL no Docker, com a configuração de acesso ao banco. |
| Caio Gomes | interface | Criou o `ClienteController` e a página `clientes.html`, com CSS e JavaScript próprios (busca, contador e confirmação ao excluir). |
| Matheus Fernandes | padrões de projeto | Aplicou o padrão Strategy às regras de validação do nome e criou o `ClienteService`, separando o código em camadas. |
| Matheus Fernandes | testes | Escreveu os testes das regras, do serviço (com Mockito) e do repositório (com o MySQL), usando JUnit 5. |

## Temas do bimestre

| Tema | Como foi aplicado | Onde está no código |
| --- | --- | --- |
| Classes de manipulação de dados de BD | A entidade `Cliente`, marcada com `@Entity`, vira a tabela `cliente`, que o Hibernate cria sozinho (`ddl-auto=update`). O `ClienteRepository` estende `JpaRepository` e já vem com `save`, `findAll`, `findById` e `deleteById`, sem escrever SQL. O MySQL roda no Docker. | `Cliente.java`, `ClienteRepository.java`, `docker-compose.yml`, `application.properties` |
| Interface web | A página Thymeleaf envia os formulários ao `ClienteController`. O controller repassa ao `ClienteService` e volta para a lista (`redirect:/clientes`). Se uma regra recusar o nome, a mensagem aparece em vermelho na página. | `ClienteController.java`, `templates/clientes.html`, `static/css/clientes.css`, `static/js/clientes.js` |
| Padrões de projeto e boas práticas | **Strategy:** cada regra do nome (obrigatório, mínimo de 3 letras, sem números) é uma classe que implementa `RegraDeNome`. O `ClienteService` recebe a lista de regras do Spring e aplica todas sem saber quais são. Uma regra nova é só uma classe nova, sem mudar o serviço. **Boa prática:** separação em camadas. O controller cuida da tela, o serviço das regras e o repositório do banco. Assim a regra vale para qualquer caminho, não só para o `required` do HTML, e pode ser testada sem servidor. | `RegraDeNome.java`, `NomeObrigatorio.java`, `NomeMinimo.java`, `NomeSemNumeros.java`, `ClienteService.java` |
| Teste unitário | **JUnit 5:** as regras são testadas sozinhas, sem Spring e sem banco. **Mockito:** o serviço é testado com um repositório simulado. Os testes conferem se ele tira os espaços do nome, se não salva um nome inválido e se altera um cliente que já existe. **Repositório:** é testado com o MySQL de verdade, e o `@Transactional` desfaz o que foi gravado. Ao todo são 12 testes, e todos passam. | `src/test/java/com/example/aula/`: `RegrasDeNomeTest.java`, `ClienteServiceTest.java`, `ClienteRepositoryTest.java` |

## Tecnologias

| Recurso | Versão |
| --- | --- |
| Java | 17 (versão alvo no `pom.xml`); roda em JDK 17 ou superior, testado com JDK 17 |
| Spring Boot | 4.1.2 |
| Spring Framework (Spring MVC) | 7.0.10 |
| Spring Data JPA | 4.1.2 |
| Hibernate ORM | 7.4.13.Final |
| Thymeleaf | 3.1.5 |
| Tomcat (embutido) | 11.0.27 |
| MySQL (imagem Docker) | 8.0 |
| MySQL Connector/J | 9.7.0 |
| JUnit Jupiter | 6.0.3 |
| Mockito | 5.23.0 |
| Maven | 3.10.1 (via Maven Wrapper, `./mvnw`) |

## Estrutura do projeto

```text
aula/
├── docker-compose.yml
├── pom.xml
├── mvnw / mvnw.cmd
└── src/
    ├── main/
    │   ├── java/com/example/aula/
    │   │   ├── AulaApplication.java
    │   │   ├── Cliente.java              (entidade)
    │   │   ├── ClienteRepository.java    (acesso ao banco)
    │   │   ├── ClienteService.java       (regras de negócio)
    │   │   ├── ClienteController.java    (interface web)
    │   │   ├── RegraDeNome.java          (Strategy)
    │   │   ├── NomeObrigatorio.java
    │   │   ├── NomeMinimo.java
    │   │   └── NomeSemNumeros.java
    │   └── resources/
    │       ├── application.properties
    │       ├── static/css/clientes.css
    │       ├── static/js/clientes.js
    │       └── templates/clientes.html
    └── test/java/com/example/aula/
        ├── AulaApplicationTests.java
        ├── RegrasDeNomeTest.java
        ├── ClienteServiceTest.java
        └── ClienteRepositoryTest.java
```

## Como foi realizado

1. **Planejamento:** a equipe dividiu o trabalho pelos quatro temas. O Caio ficou com dados e interface, e o Matheus com padrões e testes. Cada parte foi feita em uma branch própria e entrou no `main` por Pull Request, na ordem do guia.
2. **Desenvolvimento:** escolhemos a interface web com Thymeleaf para o sistema rodar em qualquer navegador, inclusive pelo Codespaces. A validação do nome saiu do HTML e foi para o serviço, para valer em qualquer caminho de gravação. O padrão Strategy permite criar uma regra nova sem mudar o serviço.
3. **Dificuldades:** organizar o trabalho em branches e Pull Requests. Um erro de escape no regex de `NomeSemNumeros` (`\d` precisa ser escrito `\\d` em Java) foi pego na compilação. Rodar o banco e os testes exigiu o MySQL no ar pelo Docker.
4. **Aprendizados:** mapear uma classe para uma tabela com JPA, ligar uma página ao controller e ao serviço, separar o código em camadas, aplicar o padrão Strategy e testar com JUnit e Mockito sem depender do banco.

## Como executar

Ambiente: GitHub Codespaces (Java e Docker já disponíveis). Abra o repositório no Codespaces e rode, no terminal, dentro da pasta `aula`:

```bash
# 1. Subir o banco de dados
docker compose up -d

# 2. Rodar os testes (o MySQL precisa estar no ar)
./mvnw test

# 3. Executar a aplicação
./mvnw spring-boot:run
```

Com a aplicação no ar, abra a aba **PORTS**, porta 8080, e acesse `/clientes` no navegador.

## Demonstração

Validação do nome pelo padrão Strategy: ao salvar "Aa2", a página mostra o erro e mantém a lista de clientes, com busca e contador.

![Aplicação funcionando](docs/tela-erro.png)

## Próximos passos

- Novos campos no cliente (telefone, e-mail, CPF), cada um com as suas regras.
- Paginação e ordenação da lista.
- Login, para só usuários autorizados alterarem os dados.
- Teste da interface web (controller) com MockMvc.

## Autores

Equipe Caio Gomes e Matheus Fernandes, turma SIN05NA, Multivix Vitória, 2026/2. Professora: Juliana Rodrigues de Lima Meirelles.
