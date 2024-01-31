## Linting

El estilo del código se verifica utilizando [golangci-lint](https://golangci-lint.run/). El archivo con la configuración utilizado para el linter se encuentra en `.golangci.yml`. El linting se ejecuta durante el proceso de [integración continua](#ci). Para ejecutarlo localmente utiliza:

```bash
make lint
```

## Pruebas unitarias

Las pruebas unitarias se añaden siempre que es posible. Se realizan dentro de la metodología [TDD](#bdd--tdd). Se encuentran en archivos terminados en `_test.go` que acompañan a los archivos probados. Se ejecutan durante la [integración continua](#ci). Para ejecutarlos localmente utiliza:

```bash
make test_unit
```

Para asegurar que son unitarios, se utilizan mocks. Se generan utilizando [mockery](https://vektra.github.io/mockery/latest/). Para regenerarlos ejecuta:

```bash
make generate
```

## Pruebas de integración

Las pruebas de integración comprueban la correcta integración entre los diferentes componentes del sistema. Son intermedias entre las pruebas unitarias (donde se utilizan mocks cualquier componente que no sea el que se está probando) y las pruebas funcionales (donde el sistema se ejecuta como una caja negra). En este caso, se utiliza la conexión con la cache pero se simula el tiempo. Se ejecutan durante la [integración continua](#ci). Para ejecutarlas localmente, utiliza:

```bash
make test_integration
```

## Pruebas funcionales

Las pruebas funcionales (o e2e) son pruebas que cubren el sistema de extremo a extremo. Se encuentran en la carpeta `test_e2e/` y se realizan bajo la práctica [BDD](#bdd--tdd). Se ejecutan durante la [integración continua](#ci). Para ejecutarlos localmente, utiliza:

```bash
make test_e2e
```

## Analizador estático

El análisis estático del código es realizado por [sonarcloud](https://sonarcloud.io/project/overview?id=FrancoLiberali_uala_challenge). Comprueba si hay "bad smells", problemas de seguridad, cobertura de pruebas, etc.. Para que un pull request sea aceptada, se deben pasar estos controles.

## BDD + TDD

El proyecto, como es habitual en mi trabajo, se realizó siguiendo el método BDD ([Behaviour-Driven Development](https://cucumber.io/docs/bdd/)) + TDD ([Test-Driven Development](https://martinfowler.com/bliki/TestDrivenDevelopment.html)):

![BDD + TDD](https://www.andolasoft.com/blog/wp-content/uploads/2015/05/TDD-vs-BDD.jpg)

En el proceso BDD, las pruebas de características (o pruebas e2e) se escriben en lenguaje gherkin y se encuentran en `test_e2e/features`. La ejecución de estas pruebas se automatiza utilizando la biblioteca godogs. En el proceso TDD, las pruebas unitarias se escriben junto con el código correspondiente (siempre que sea posible).

## Pull requests

La rama principal está protegida y sólo se puede añadir nuevo código mediante pull requests. Deben pasar el proceso de [integración continua](#ci) para ser aceptados.

## CI

El proceso de integración continua se ejecuta cada vez que se hace un pull request o commit a la rama principal. Se basa en Github Actions.

## CD

El proceso de entrega continua se ejecuta cada vez que se realiza un commit en la rama principal y el proceso de CI tiene éxito. Construye las funciiones AWS Lambda y las despliegas.

## Arquitectura hexagonal

El código se creó siguiendo el [patrón de arquitectura hexagonal](https://alistair.cockburn.us/hexagonal-architecture/):

![arquitectura hexagonal](https://upload.wikimedia.org/wikipedia/commons/thumb/7/75/Hexagonal_Architecture.svg/313px-Hexagonal_Architecture.svg.png)

Siguiéndolo, los componentes que interactúan con servicios externos (tiempo, cache redis) están aislados en los paquetes `app/adapters` y `app/repository`, mientras que el core business que está en `app/service` sólo depende de interfaces. Esto permite hacer pruebas unitarias de forma sencilla utilizando mocks y el intercambio de componentes si es necesario, sin modificar la lógica de negocio.
