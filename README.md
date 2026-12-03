# Testes Unitários Automatizados
> 📘 Repositório de estudo · programa Catalisa · parte do meu caderno: [github.com/k3vinrich4rd](https://github.com/k3vinrich4rd)

## O que pratiquei aqui
- Testes unitários de `Calculo` e de `PessoaService` (8 `@Test`)
- Separação entre regra (`Calculo`) e serviço com persistência (`PessoaService`)

## Stack
- Java 11 · Spring Boot 2.7.3 · Spring Data JPA · PostgreSQL · Lombok · JUnit · Maven

## Como rodar
O contexto Spring pede PostgreSQL (`teste_automatizado`); os testes ficam em `src/test`:
```bash
./mvnw test
```

## Por onde começar a ler
- [`src/main/java/testeAutomatizados/testeUnitariosAutomatizados/Calculo.java`](src/main/java/testeAutomatizados/testeUnitariosAutomatizados/Calculo.java) — regra pura
- [`src/test/java/testeAutomatizados/testeUnitariosAutomatizados/CalculoTest.java`](src/test/java/testeAutomatizados/testeUnitariosAutomatizados/CalculoTest.java) — testes da regra
- [`src/test/java/testeAutomatizados/testeUnitariosAutomatizados/service/PessoaServiceTest.java`](src/test/java/testeAutomatizados/testeUnitariosAutomatizados/service/PessoaServiceTest.java) — testes do service

## O que eu faria diferente hoje
- Usar Mockito para isolar o repositório e `@ParameterizedTest` para os casos de cálculo.
- Rodar os testes de unidade sem subir o contexto Spring.
