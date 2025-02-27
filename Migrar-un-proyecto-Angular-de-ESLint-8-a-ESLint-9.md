# Migrar un proyecto Angular de ESLint 8 a 9

La versión 9 de ESLint trae consigo una nueva forma de configuración llamada **Flat Config** que complica bastante la migración del proyecto Angular, porque también han cambiado bastantes paquetes necesarios para aplicar ESLint a un proyecto Angular con typescript `angular-eslint` y `typescript-eslint`.

Hasta ESLint 8, eran necesarios varios paquetes de `angular-eslint` para poder hacer funcionar ESLint en Angular, por ejemplo un proyecto con Angular 18 necesitaba:
```json
    "@angular-eslint/builder": "18.1.0",
    "@angular-eslint/eslint-plugin": "18.1.0",
    "@angular-eslint/eslint-plugin-template": "18.1.0",
    "@angular-eslint/schematics": "18.1.0",
    "@angular-eslint/template-parser": "18.1.0",
```

En cuanto a `typescript-eslint` eran necesarios los siguientes paquetes:
```json
    "@typescript-eslint/eslint-plugin": "^7.16.1",
    "@typescript-eslint/parser": "^7.16.1",
```

Esto hacía un poco engorrosa la actualización a nuevas versiones, además de tener el package.json plagado de paquetes simplemente por aplicar un linter.

Aprovechando el cambio tan grande que ha sido ESLint 9, los equipos detrás de `angular-eslint` y `typescript-eslint` han decidido "comprimir" todo en un único paquete para angular y otro para typescript. 

Por tanto con ESLint 9 para `angular-eslint` necesitamos instalar el paquete:
```json
    "angular-eslint": "18.3.0",
```

Y para `typescript-eslint`:
```json
    "typescript-eslint": "8.3.0"
```

El resto de paquetes necesarios para integrarse con `prettier` siguen siendo los mismos:
```json
    "eslint-config-prettier": "^9.1.0",
    "eslint-plugin-prettier": "^5.2.1",
    "prettier": "^3.3.3",
```

Con ESLint 8 necesitabamos un fichero de configuración `.eslintrc.json` y se podía usar otro fichero de configuración para omitir ficheros/carpetas `.eslintignore`. Pero como hemos comentado al principio, ESLint 9 trae consigo la **Flat Config**, que es la que usa por defecto, por lo tanto, para esta nueva configuración es necesario un fichero de configuración `eslint.config.js`.

Un ejemplo de un fichero de configuración con la **Flat Config** sería el siguiente:
```js
// @ts-check
const eslint = require("@eslint/js");
const tseslint = require("typescript-eslint");
const angular = require("angular-eslint");
const eslintConfigPrettier = require('eslint-config-prettier');
const eslintPluginPrettier = require('eslint-plugin-prettier');
const eslintPluginPrettierRecommended = require('eslint-plugin-prettier/recommended');

module.exports = tseslint.config(
  {
    ignores: [
      "**/node_modules",
      "**/dist",
      "**/coverage",
      "**/package.json",
      "**/package-lock.json",
      "**/.history"
    ],
    files: ["**/*.ts"],
    extends: [
      eslint.configs.recommended,
      ...tseslint.configs.recommended,
      ...tseslint.configs.stylistic,
      ...angular.configs.tsRecommended,
    ],
    processor: angular.processInlineTemplates,
    languageOptions: {
      ecmaVersion: 2022,
      parserOptions: {
          project: true,
          tsconfigRootDir: __dirname,
      },
    },
    plugins: {
      '@typescript-eslint': tseslint.plugin,
      prettier: eslintPluginPrettier
    },
    rules: {
      "@angular-eslint/component-class-suffix": [
        "error",
        {
          "suffixes": [
            "Page",
            "Component"
          ]
        }
      ],
      "@angular-eslint/component-selector": [
        "error",
        {
          "type": "element",
          "prefix": [
            "app",
          ],
          "style": "kebab-case"
        }
      ],
      "@angular-eslint/directive-selector": [
        "error",
        {
          "type": "attribute",
          "prefix": [
            "app",
          ],
          "style": "camelCase"
        }
      ],
      "@typescript-eslint/naming-convention": 0,
      "@typescript-eslint/ban-tslint-comment": "error",
      "@typescript-eslint/explicit-function-return-type": "error",
      "@typescript-eslint/array-type": [
        "error",
        {
          "default": "array-simple",
          "readonly": "array-simple"
        }
      ],
      "@typescript-eslint/consistent-generic-constructors": [
        "error",
        "constructor"
      ],
      // This rule requires strictNullChecks: true to work properly
      "@typescript-eslint/no-unnecessary-boolean-literal-compare": "warn",
      "@typescript-eslint/prefer-optional-chain": "error",
      "@typescript-eslint/explicit-member-accessibility": [
        "error",
        {
          "accessibility": "explicit",
          "overrides": {
            "constructors": "no-public"
          },
          "ignoredMethodNames": [
            "ngOnChanges",
            "ngOnInit",
            "ngDoCheck",
            "ngAfterContentInit",
            "ngAfterContentChecked",
            "ngAfterViewInit",
            "ngAfterViewChecked",
            "ngOnDestroy"
          ]
        }
      ],
      "@typescript-eslint/no-duplicate-enum-values": "error",
      "@typescript-eslint/no-useless-empty-export": "error",
      "@typescript-eslint/member-ordering": "error",
      "@typescript-eslint/prefer-enum-initializers": "error",
      "@typescript-eslint/no-unused-expressions": "off",
      ...eslintConfigPrettier.rules,
      ...eslintPluginPrettierRecommended.rules
    },
  },
  {
    files: ["**/*.html"],
    extends: [
      ...angular.configs.templateRecommended,
      // ...angular.configs.templateAccessibility,
    ],
    rules: {},
  },
  {
    files: ["**/*.html"],
    ignores: ["**/inline-template-*.component.html"],
    plugins: {
      prettier: eslintPluginPrettier
    },
    rules: {
      "prettier/prettier": [
        "error",
        {
          "parser": "angular",
          "endOfLine": "auto"
        }
      ],
      ...eslintPluginPrettierRecommended.rules
    },
  }
);
```

En el caso de tener un workspace con la app base y una o más libs/apps en la carpeta projects, si queremos aplicar reglas diferentes a cada lib/app, tenemos que añadir un fichero de configuración `eslint.config.js` en la misma carpeta que el package.json de dicha lib/app. El fichero es recomendable que importe el fichero `eslint.config.js` base del workspace y luego sobreescriba las rules que sean diferentes. Por ejemplo, si quiero que los selectores de los componentes y directivas de mi lib empiecen con el prefijo `lib`:

```js
// @ts-check
const tseslint = require("typescript-eslint");
const rootConfig = require('../../eslint.config.js');
module.exports = tseslint.config(
    // Apply the root config first
  ...rootConfig,
  {
    files: ["**/*.ts"],
    rules: {
      "@angular-eslint/component-class-suffix": [
        "error",
        {
          "suffixes": [
            "Component"
          ]
        }
      ],
      "@angular-eslint/component-selector": [
        "error",
        {
          "type": "element",
          "prefix": [
            "lib"
          ],
          "style": "kebab-case"
        }
      ],
      "@angular-eslint/directive-selector": [
        "error",
        {
          "type": "attribute",
          "prefix": [
            "lib"
          ],
          "style": "camelCase"
        }
      ],    
    }
  }
);
);
```
Por último, si queremos aplicar esta config de eslint sobre la lib utilizando el comando `ng lint`, tenemos que añadir al `angular.json`:

```js
"architect": {
        // other configs like build/test...
        "lint": {
          "builder": "@angular-eslint/builder:lint",
          "options": {
            "lintFilePatterns": ["projects/project_name/**/*.ts", "projects/project_name/**/*.html"],
            "eslintConfig": "projects/project_name/eslint.config.js"

          }
        }
```
Sino especificamos el `eslintConfig` aplicará la config root. Es necesario sustituir `project_name` por el nombre del proyecto según corresponda.

Si estamos en un proyecto recién creado, existe la opción de utilizar schematics con el comando `ng add`:
```bash
ng add @angular-eslint/schematics
```
Qué si estamos en las últimas versiones de Angular (probado con Angular 18 y 19), directamente añadirá al proyecto todos los paquetes necesarios para configurar **ELint 9** y puede que nos cree el fichero `eslint.config.js` root. También debería añadir al `angular.json` en la sección referente al `cli`:
```json
  "cli": {
    "schematicCollections": ["@angular-eslint/schematics"]
  },
```
En el caso de que en tu `angular.json` no aparezca eslint en la sección del `cli` puedes añadirlo a mano o ejecutar el siguiente comando dentro de tu proyecto:
```bash
ng config cli.schematicCollections "[\"angular-eslint\"]"

```

# Uso de `lint-staged`

Sí estás usando `lint-staged` para aplicar ESLint solo en los ficheros incluidos en el commit y la config es diferente para cada app, es necesario que cada app/lib tenga creado su fichero de configuración para `lint-staged` a la altura de su `package.json`. Si solo tienes un fichero de configuración, aplicará a todos los ficheros las reglas del `eslint.config.js` a todo.