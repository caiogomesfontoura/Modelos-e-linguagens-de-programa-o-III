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
| Caio Gomes | dados (entidade e repositório) | Resumo em uma frase |
| Caio Gomes | interface | Resumo em uma frase |
| Matheus Fernandes | padrões de projeto | Resumo em uma frase |
| Matheus Fernandes | testes | Resumo em uma frase |

## Temas do bimestre

Especifique, para cada um dos quatro temas, como ele foi aplicado e onde está no código.

| Tema | Como foi aplicado | Onde está no código |
| --- | --- | --- |
| Classes de manipulação de dados de BD | Ex.: entidade `Cliente` e `ClienteRepository` com Spring Data JPA | `src/main/java/.../Cliente.java`, `ClienteRepository.java` |
| Interface web | Explique como a página, o controller e o serviço (ou repositório) se ligam | `src/main/java/.../ClienteController.java` e `src/main/resources/templates/clientes.html` |
| Padrões de projeto e boas práticas | Qual padrão foi aplicado, por quê, e o que melhorou no código | Classe(s) e pacote(s) onde o padrão aparece |
| Teste unitário | O que foi testado e com que ferramenta (JUnit) | `src/test/java/...` |

## Tecnologias

| Recurso | Versão |
| --- | --- |
| Java | 17 (versão alvo no `pom.xml`); roda em JDK 17 ou superior, testado com JDK 21 |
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

Conte, em poucos parágrafos, como o trabalho foi feito:

1. **Planejamento:** como a equipe dividiu as partes e combinou o que cada um faria.
A equipe dividiu o trabalho pelos quatro temas. O Caio ficou com dados e interface, e o Matheus com padrões e testes. Cada parte foi feita em uma branch própria e entrou no main por Pull Request, na ordem do guia.
3. **Desenvolvimento:** as principais decisões técnicas e o porquê (por exemplo, "escolhemos a interface web para rodar em qualquer computador").
Eescolhemos a interface web com Thymeleaf para o sistema rodar em qualquer navegador, inclusive pelo Codespaces.A validação do nome saiu do HTML e foi para o serviço, para valer em qualquer caminho de gravação.
5. **Dificuldades:** o que deu errado ou foi mais difícil e como foi resolvido.
Organizar o trabalho em branches e Pull Requests. Um erro de escape no regex de NomeSemNumeros (\d precisa ser \\d em Java) foi pego na compilação. Rodar o banco e os testes exigiu o MySQL no ar pelo Docker.
7. **Aprendizados:** o que a equipe aprendeu sobre os conceitos vistos nas aulas.
Mapear uma classe para uma tabela com JPA, ligar uma página ao controller e ao serviço, separar o código em camadas, aplicar o padrão Strategy e testar com JUnit e Mockito sem depender do banco.

## Como executar

Ambiente: GitHub Codespaces (Java e Docker já disponíveis). Abra o repositório no Codespaces e rode, no terminal, dentro da pasta `aula`:

```bash
# 1. Subir o banco de dados
docker compose up -d

# 2. Executar a aplicação
./mvnw spring-boot:run
```

Com a aplicação no ar, abra a aba **PORTS**, porta 8080, e acesse `/clientes` no navegador.

## Demonstração

docs/
  tela-erro.png


## Próximos passos

- Ideias de melhoria que ficaram de fora (por exemplo, validações, novos campos, autenticação).

## Autores

Equipe Caio Gomes e Matheus Fernandes, turma SIN05NA, Multivix Vitória, 2026/2. Professora: Juliana Rodrigues de Lima Meirelles.
