# Aplicación de estategias de generación de datos en los escenarios de pruebas

Inicialmente contamos con 40 escenarios de pruebas, 20 en Kraken y 20 en playwright. Para llegar a los 120 escenarios decidimos aplicar las estrategias de generación de datos a priori, pseudo aleatorio y aleatorio para cada uno de los 40 escenarios. 
Con el fin de poder reutilizar los generadores de datos bien sea por Kraken o Playwright creamos un nuevo directorio en el repositorio llamado [`data-generators`](https://github.com/jhalep-miso/issues-automatizacion-pruebas/tree/main/data-generators) que contiene una librería local que empaqueta las clases de generación de datos asociada a cada estrategia. Cada estrategia implementa la interfaz `DataGenerator`: 

```typescript
export interface DataGenerator {
  generateName(): string;
  generateSentence(): string;
  generateParagraph(): string;
  generateNumber(): string;
  generateEmail(): string;
  generateString(): string;
  generateDate(): string;
  generateUrl(): string;
}
```

De esta forma al instanciar la clase correspondiente a cada estrategia se pueden solicitar mediante estos métodos los datos necesarios para la ejecución de los escenarios de prueba.

[`AprioriGenerator`](https://github.com/jhalep-miso/issues-automatizacion-pruebas/blob/main/data-generators/src/apriori-generator.ts): Esta clase cuando es inicializada realiza la lectura del archivo CSV que se encuentra en la ruta `doc/apriori.csv`. Al cargar el archivo se procesan las filas para ser almacenadas en un arreglo de datos, el cual es accedido de forma aleatoria cuando se llama alguno de los métodos definidos por la interfaz. Este archivo contiene una lista de datos aleatorios predefinidos con las columnas correspondientes para generar los siguientes tipos de datos:
	- firstName
	- sentence
	- number
	- email
	- datetime
	- url
	- paragraph

[`PseudoGenerator`](https://github.com/jhalep-miso/issues-automatizacion-pruebas/blob/main/data-generators/src/pseudo-generator.ts): Esta clase al ser inicializada realiza un llamado al API de mockaroo para consumir el json que se encuentra en la url https://my.api.mockaroo.com/mock.json?key=d8be7f40. El resultado de esta llamada al API es almacenado en un array que es accedido cada vez que se llaman los métodos para generación de datos. Cada vez que se realiza un llamado se genera un conjunto de datos aleatorios distintos, los cuales son definidos mediante el schema que se muestra a continuación:

<img width="1155" alt="Screenshot 2024-05-19 at 8 50 52 PM" src="https://github.com/jhalep-miso/issues-automatizacion-pruebas/assets/158525971/f489dc23-3ab0-4df3-b038-5e2d317107c6">


[`RandomGenerator`](https://github.com/jhalep-miso/issues-automatizacion-pruebas/blob/main/data-generators/src/random-generator.ts): Esta clase utiliza internamente la librería `@faker-js/faker`, de forma que para cada método de generación de datos se invoca una función de esta librería correspondiente al tipo de dato requerido.
# Integración de los generadores de datos en Kraken
Npm permite la utilización de [local paths](https://docs.npmjs.com/cli/v10/configuring-npm/package-json#local-paths) para acceder a un directorio local que contiene una librería. De esta forma podemos acceder a las clases de la librería de generación de datos.

```json
{
  "name": "kraken-ghost-tests",
  "version": "1.0.0",
  ...
  "dependencies": {
    ...
    "data-generators": "file:../data-generators",
    ...
  },
  ...
}
```

Basándonos en la implementación de la clase interna de Kraken para la generación de datos [KrakenFaker](https://github.com/TheSoftwareDesignLab/Kraken/blob/master/src/utils/KrakenFaker.ts) decidimos construir las siguientes clases que heredan de las clases generadoras mencionadas anteriormente
- [`KrakenAPrioriGenerator`](https://github.com/jhalep-miso/issues-automatizacion-pruebas/blob/main/ghost-e2e-kraken/src/web/data-generators/KrakenAPrioriGenerator.ts) hereda de `AprioriGenerator`
- [`KrakenPseudoGenerator`](https://github.com/jhalep-miso/issues-automatizacion-pruebas/blob/main/ghost-e2e-kraken/src/web/data-generators/KrakenPseudoGenerator.ts) hereda de `PseudoGenerator`
- [`KrakenRandomGenerator`](https://github.com/jhalep-miso/issues-automatizacion-pruebas/blob/main/ghost-e2e-kraken/src/web/data-generators/KrakenRandomGenerator.ts) hereda de `RandomGenerator`

Estas son clases singleton que se instancian durante la ejecución de cada escenario y que contienen la lógica necesaria para la generación de datos aleatorios a partir de tokens recibidos del Gherkin y la reutilización de valores previamente generados. La instanciación se realiza mediante un método sencillo llamado [`getGenerator`](https://github.com/jhalep-miso/issues-automatizacion-pruebas/blob/main/ghost-e2e-kraken/src/web/data-generators/generator.provider.ts) que recibe el tipo de generación de datos que se definió en el escenario.

Mediante el método `defineParameterType` proporcionado por cucumber, es posible definir un nuevo parámetro proveniente de los escenarios Gherkin y a partir de la información del escenario definir la transformación y estrategia de generación de datos a utilizar. Así entonces se define la nueva propiedad llamado `generated-string` y que será utilizada en los step definitions para referenciar los tokens a transformar:

```typescript
Given(
  "I create a new post with title {generated-string} and content {generated-string}",
  async function (this: KrakenWorld, title: string, content: string) {
    await this.postPage.navigateToCreatePost();
    await this.postPage.setPostTitle(title);
    await this.postPage.setPostContent(content);
    await this.postPage.publishPost();
    await this.postPage.setEditPostUrl();
    await this.postPage.setPublishedPostUrl();
  }
);
```

## Escenarios y definición de estrategia a utlizar
Finalmente, solo hace falta establecer el tipo de estrategia de generación de datos para cada escenario. Para esto hacemos uso de los tags que se pueden agregar en cada archivo `*.feature`. Mediante un hook podemos [acceder a los tags](https://github.com/jhalep-miso/issues-automatizacion-pruebas/blob/main/ghost-e2e-kraken/src/web/support/parameter-types.ts) definidos en el gherkin y así identificar la estrategia a utilizar

```typescript
let currentTags: string[] = [];

Before(function (scenario) {
    currentTags = scenario?.pickle?.tags?.map((tag) => tag.name!) || [];
});
```

De esta forma un escenario inicial puede ajustarse con mínimos cambios para generar 3 escenarios con una estrategia de generación de datos distinta:
### Escenario inicial
```gherkin
Feature: Create and update Posts

  @user1 @web
  Scenario: Create a post and update the access to Members Only and verify the banner message
    Given I Login with "<EMAIL>" and "<PASSWORD>"
    And I wait for 2 seconds
    And I create a new post with title "$name_1" and content "$name_2"
    And I wait for 2 seconds
    And I navigate to the created post
    When I wait for 2 seconds
    And I update the created post access to "Members only"
    And I navigate to the created post
    And I wait for 2 seconds
    Then I should see the post title "$$name_1" and a banner with text "This post is for subscribers only"
```

### Escenario con estrategia de datos aleatorios:
Se utiliza el tag `@random` para indicar la estrategia a utilizar:
```gherkin
Feature: Create and update Posts

  @user1 @web @random
  Scenario: Create a post and update the access to Members Only and verify the banner message
    Given I Login with "<EMAIL>" and "<PASSWORD>"
    And I wait for 2 seconds
    And I create a new post with title "$sentence_1" and content "$paragraph_1"
    And I wait for 2 seconds
    And I navigate to the created post
    When I wait for 2 seconds
    And I update the created post access to "Members only"
    And I navigate to the created post
    And I wait for 2 seconds
    Then I should see the post title "$$sentence_1" and a banner with text "This post is for subscribers only"
```

### Escenario con estrategia de datos a priori
Se utiliza el tag `@a-priori` para indicar la estrategia a utilizar:
```gherkin
Feature: Create and update Posts

  @user1 @web @a-priori
  Scenario: Create a post and update the access to Members Only and verify the banner message
    Given I Login with "<EMAIL>" and "<PASSWORD>"
    And I wait for 2 seconds
    And I create a new post with title "$sentence_1" and content "$paragraph_1"
    And I wait for 2 seconds
    And I navigate to the created post
    When I wait for 2 seconds
    And I update the created post access to "Members only"
    And I navigate to the created post
    And I wait for 2 seconds
    Then I should see the post title "$$sentence_1" and a banner with text "This post is for subscribers only"
```

### Escenario con estrategia de datos pseudo aleatorios:
Se utiliza el tag `@pseudo` para indicar la estrategia a utilizar:
```gherkin
Feature: Create and update Posts

  @user1 @web @pseudo
  Scenario: Create a post and update the access to Members Only and verify the banner message
    Given I Login with "<EMAIL>" and "<PASSWORD>"
    And I wait for 2 seconds
    And I create a new post with title "$sentence_1" and content "$paragraph_1"
    And I wait for 2 seconds
    And I navigate to the created post
    When I wait for 2 seconds
    And I update the created post access to "Members only"
    And I navigate to the created post
    And I wait for 2 seconds
    Then I should see the post title "$$sentence_1" and a banner with text "This post is for subscribers only"
```

De esta manera quedan definidos 60 escenarios en Kraken aplicando las estrategias de generación de datos de la siguiente manera:
- 01 al 20: Generación aleatoria
- 21 al 40: Generación de datos a priori
- 41 al 60: Generación de datos pseudo aleatoria
En la carpeta features se encuentran los escenarios incluyendo la estrategia en el nombre del archivo

```
.
└── ghost-e2e-kraken
    └── features
        ├── 01-create-post-for-members-only-random.feature
        ├── ...
        ├── 20-create-page-and-delete-it-random.feature
        ├── 21-create-post-for-members-only-a-priori.feature
        ├── ...
        ├── 40-create-page-and-delete-it-a-priori.feature
        ├── 41-create-post-for-members-only-pseudo.feature
        ├── ...
        ├── 60-create-page-and-delete-it-pseudo.feature
```

# Integración de los generadores de datos en Playwright

Al igual que en caso de Kraken, se utlizaron los local paths para añadir el proyecto de [data-generators](https://github.com/jhalep-miso/issues-automatizacion-pruebas/tree/main/data-generators) a las dependencias de [ghost-e2e-playwright](https://github.com/jhalep-miso/issues-automatizacion-pruebas/tree/main/ghost-e2e-playwright). Para integrar las generación de datos con los tests de playwright, se hizo uso de la [parametrización y extensión](https://playwright.dev/docs/test-parameterize) de los tests, de tal forma que cada test tuviera acceso a todas las estrategias de generación de datos, y que se pudiera generar un grupo de tests dinámicamente por cada estratégia.

## Extensión del contexto de los tests con las estrategias de generación de datos

El método `test.extend` permite crear otro objeto para definir pruebas, el cuál extiende su "contexto" con otros tipos (y respectivos objetos) que se den como parámetros. En nuestro caso, queremos extender cada test con `DataGenerationProvider` el cual nos permitirá acceder a cualquier estrategia de generación de datos. Esto se hace de la siguiente manera:

```ts
import { test as base } from "@playwright/test"

export const test = base.extend<{ dataProvider: DataGenerationProvider }>({
  dataProvider: async ({ page }, use) => {
    const provider = await TestData.getProvider()
    await use(provider)
  }
})
```

Como se puede observar, el objeto de prueba se extiende con el tipo `{ dataProvider: DataGenerationProvider }`, y se indica de qué forma se crea y se utiliza dicho `dataProvider`. El argumento `use` es una [Continuación](https://en.wikibooks.org/wiki/Haskell/Continuation_passing_style) con tipo `DataGenerationProvider => Promise<void>` el cuál es utilizado para determinar el flujo del programa de la prueba. En este caso, simplemente estamos diciendo que debemos obtener el `provider` mediante `TestData.getProvider()`, y luego debemos ejecutar el test utilizando dicho provider (`await use(provider)`). Con este nuevo objeto `test`, se pueden definir las pruebas de la siguiente manera:

```ts
test("test Description", async ({ page, dataProvider }) => {
...
})
```
De esta forma, el `dataProvider` está disponible para cualquier prueba definida con nuestro nuevo `test`. Durante la ejecución de la prueba, primero se ejecutará el código especificado en `dataProvider: async ({ page }, use) => { ... }`, y luego se ejecutará el cuerpo de la prueba como tal.

## Inicialización lazy de las estrategias de generación de pruebas

Como la inicialización de las estrategias requieren de la lectura de archivos y llamados a APIs, se decidió abstraer la inicialización de estos recursos de tal forma que estas lecturas y llamados no se hagan por cada ejecución individual de las pruebas. Para ello, se definió la clase `TestDataRef`, la cual representa una variable `lazy` que contiene un `DataGenerationProvider`:

```ts
class TestDataRef {
  private provider: DataGenerationProvider

  constructor() { }

  getProvider(): Promise<DataGenerationProvider> {
    return !this.provider ? DataGenerationProvider.initialize() : Promise.resolve(this.provider)
  }
}

export const TestData = new TestDataRef()
```

La idea es que esta variable `memoize` un `provider`. La primera vez que se llame a `getProvider()`, se inicializarán los recursos que necesita el `DataGenerationProvider`, y se guardará el objeto en el atributo `provider`; los siguientes llamados a `getProvider` simplemente devolveran inmediatamente el provider que ya fue inicializado. El primer llamado a `getProvider()` lo hacemos en `global.setup.ts`, el cual se ejecuta antes de cualquier archivo de pruebas: 

```ts
setup(
  "Delete all created entities in Ghost before running tests",
  async ({ page }) => {
    await TestData.getProvider()
    const adminPage = await new AdminLoginPage(page, Config.user).signIn()
    await cleanupGhost(adminPage)
  }
)
```

Finalmente, definimos la clase `DataGenerationProvider`, la cual se encarga de inicializar y exponer todas 3 las estratégias de generación de datos que tenemos disponibles:

```ts
export type DataGenerationMode = "apriori" | "pseudo" | "random"

export class DataGenerationProvider {

  private constructor(readonly select: Record<DataGenerationMode, DataGenerator>) { }

  static async initialize(): Promise<DataGenerationProvider> {
    const apriori = new AprioriGenerator()
    const pseudo = new PseudoGenerator()
    const random = new RandomGenerator()

    await Promise.all([apriori.initialize(), pseudo.initialize()])

    return new DataGenerationProvider({ apriori, pseudo, random })
  }
}
```

Dado un `dataProvider: DataGenerationProvider`, podemos generar un email utilizando generación Pseudo aleatoria de la siguiente forma:

```ts
dataProvider.select.pseudo.generateEmail()
```

## Parametrización de los tests para generar grupos de tests por cada estrategia de generación de datos

Playwright permite generar tests parametrizados por alguna variable. En nuestro caso queremos generar un conjunto de pruebas por cada tipo de estrategia de generación de datos. Para ello, simplemente iteramos sobre todos los tipos de estrategias/modos de generación de datos, y creamos un conjunto de pruebas utilizando `test.describe` por cada modo. Por ejemplo, las pruebas para `Members` tienen la siguiente estructura:

```ts
const genModes: DataGenerationMode[] = ["apriori", "pseudo", "random"]

...
for (const mode of genModes) {

  test.describe(`Ghost tests for Members with ${mode} data generation`, () => {

    test("Create a member and display it on the members list", async ({ page, dataProvider }) => {
      ...
    })

    test("Edit a member from the Impersonate link", async ({ page, dataProvider }) => {
      ...
    })

    test("Delete a member and verify that their access is restricted afterwards", async ({ page, dataProvider }) => {
      ...
    })
  })
}
```

<img width="582" alt="image" src="https://github.com/jhalep-miso/issues-automatizacion-pruebas/assets/42351248/795d6ceb-5bbb-42c8-9dfc-0cceae0ccb85">

El proceso se repite en cada archivo de pruebas (`members.spec.ts`, `pages.spec.ts`, `posts.spec.ts` y `tags.spec.ts`), generando así un total de 60 pruebas en playwright

<img width="617" alt="image" src="https://github.com/jhalep-miso/issues-automatizacion-pruebas/assets/42351248/9023e130-7a76-4b0e-96de-0ea2234aea9d">

