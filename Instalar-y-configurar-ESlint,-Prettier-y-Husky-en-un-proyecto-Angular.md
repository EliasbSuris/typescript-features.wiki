# Añadir ESlint al proyecto Angular:

Añadir `@angular-eslint` al proyecto

```ng add @angular-eslint/schematics```

# Instalar y configurar Prettier con ESLint

## Paso 1: Instalar plugins

Ejecutar los siguiente comandos:

```npm install --save-dev @typescript-eslint/eslint-plugin eslint-plugin-prettier```

```npm install --save-dev prettier prettier-eslint eslint-config-prettier```

Con estos comandos vamos a instalar:
- `@typescript-eslint/eslint-plugin` es un complemento que contiene un puñado de reglas específicas para TypeScript.
- `prettier` es la librería de **Prettier**.
- `eslint-config-prettier` nos ayuda a deshabilitar todas las reglas de **ESLint** que puedan generar algún conflicto con **Prettier**.
- `eslint-plugin-prettier` ejecuta **Prettier** como una regla de **ESLint**.

## Paso 2: Configurar ESLint y Prettier

### Editar el fichero `.eslintrc.json`:

Dentro del array de `overrides` para `files` de tipo `*.ts`:

Añadir `parserOptions` justo debajo de `files` con el siguiente contenido:
``` JSON
      "parserOptions": {
        "project": ["**/tsconfig.json"]
      }
```

- El array de `extends` debe quedar con el siguiente contenido:
``` JSON
      "extends": [
        "plugin:@typescript-eslint/recommended",
        "plugin:@angular-eslint/recommended",
        "plugin:@angular-eslint/template/process-inline-templates",
        "plugin:prettier/recommended"
      ],
```
- El objeto de `rules` debe quedar con el siguiente contenido:
``` JSON
      "rules": {
        "@angular-eslint/component-class-suffix": [
          "error",
          {
            "suffixes": ["Page", "Component"]
          }
        ],
        "@angular-eslint/component-selector": [
          "error",
          {
            "type": "element",
            "prefix": ["app", "ges"],
            "style": "kebab-case"
          }
        ],
        "@angular-eslint/directive-selector": [
          "error",
          {
            "type": "attribute",
            "prefix": ["app", "ges"],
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
        "@typescript-eslint/consistent-generic-constructors": ["error", "constructor"],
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
        "@typescript-eslint/prefer-enum-initializers": "error"
      }
```
Dentro del array de `overrides` para `files` de tipo `*.html`:

- Sustituir
``` JSON
    {
      "files": [
        "*.html"
      ],
      "extends": [
        "plugin:@angular-eslint/template/recommended"
      ],
      "rules": {}
    }
```
 por:

``` JSON
    // NOTE: WE ARE NOT APPLYING PRETTIER IN THIS OVERRIDE, ONLY @ANGULAR-ESLINT/TEMPLATE¡
    {
      "files": [
        "*.html"
      ],
      "extends": [
        "plugin:@angular-eslint/template/recommended"
      ],
      "rules": {}
    },
    // NOTE: WE ARE NOT APPLYING @ANGULAR-ESLINT/TEMPLATE IN THIS OVERRIDE, ONLY PRETTIER
    {
      "files": ["*.html"],
      "excludedFiles": ["*inline-template-*.component.html"],
      "extends": ["plugin:prettier/recommended"],
      "rules": {
        // NOTE: WE ARE OVERRIDING THE DEFAULT CONFIG TO ALWAYS SET THE PARSER TO ANGULAR (SEE BELOW)
        "prettier/prettier": ["error", { "parser": "angular", "endOfLine": "auto" }]
      }
    }
```

Crear el fichero `.eslintignore` en la raíz del proyecto (mismo nivel en el que está el .eslintrc.json). Este fichero sirve para decirle a ESLint qué ficheros no debe tener en cuenta.
El contenido de este fichero será el siguiente:

>node_modules\
>dist
>coverage
>/src/testing
>package.json
>package-lock.json

Crear el fichero `.prettierrc` (al mismo nivel que `.eslintignore`). Este fichero sirve para indicar las reglas que queremos aplicar. El contenido del fichero será el siguiente:

``` JSON
{
  "tabWidth": 2,
  "useTabs": false,
  "singleQuote": true,
  "semi": true,
  "bracketSpacing": true,
  "arrowParens": "avoid",
  "trailingComma": "none",
  "bracketSameLine": true,
  "printWidth": 120,
  "endOfLine": "auto"
}
```

Crear el fichero `.prettierignore` (al mismo nivel que `.prettierrc`). Este fichero indica a prettier los ficheros que debe ignorar. El contenido del fichero será el siguiente:

>build
>coverage
>e2e
>node_modules

Añadir al `package.json` el siguiente script justo debajo del script `lint`:

``` JSON
"lint-fix": "ng lint --fix",
```

Este comando lo podemos usar para hacer que **ESLint** solucione por nosotros todas aquellas evidencias que no requieren su corrección manual.

Podemos lanzar este comando para tener el código formateado y con las reglas del linter aplicadas, gracias a la combinación de **Prettier** y **ESLint** que acabamos de configurar para que trabajen conjuntamente.

## Paso 3: Configurar IDE (VSCode/Webstorm)

### VSCode:
Instalar las siguientes extensiones:

`dbaeumer.vscode-eslint`
`esbenp.prettier-vscode`

Si quieres que VSCode formatee el código automáticamente al guardar (recomendado) añadir al fichero `settings.json` del VSCode lo siguiente:

``` JSON
    "[javascript]": {
      // "editor.defaultFormatter": "dbaeumer.vscode-eslint",
      "editor.defaultFormatter": "esbenp.prettier-vscode",
      "editor.codeActionsOnSave": {
        "source.fixAll.eslint": true
      },
      "editor.formatOnSave": false
    },
    "[typescript]": {
      // "editor.defaultFormatter": "dbaeumer.vscode-eslint",
      "editor.defaultFormatter": "esbenp.prettier-vscode",
      "editor.codeActionsOnSave": {
        "source.fixAll.eslint": true
      },
      "editor.formatOnSave": false
    },
    "[json]": {
      // "editor.defaultFormatter": "dbaeumer.vscode-eslint",
      "editor.defaultFormatter": "esbenp.prettier-vscode",
      "editor.codeActionsOnSave": {
        "source.fixAll.eslint": true
      },
      "editor.formatOnSave": false
    },
    "[html]": {
      "editor.defaultFormatter": "esbenp.prettier-vscode",
      "editor.codeActionsOnSave": {
        "source.fixAll.eslint": true
      },
      "editor.formatOnSave": false
    }
```
Si tienes problemas en encontrar el fichero `settins.json`, haz lo siguiente:

- Abre la `Command Palete` pulsando `ctrl + shift + p`
- Y escribe `Preferences: Open User Settings (JSON)`

VSCode debería coger automáticamente la configuración del fichero `.prettierrc` pero en el caso de que tengas algún problema, puedes añadir al `settings.json` la ubicación del fichero `.prettierrc` añadiendo la siguiente:

``` JSON
"prettier.configPath": ".prettierrc"
```

En VSCode, si cambias una regla en el fichero `.prettierrc`, normalmente, no se va a hacer efectiva hasta que ejecutes desde la `Command Palete` un `Developer: Reload Window`.

### Webstorm:

Para que Webstorm formatee el código automáticamente al guardar es necesario marcar la opción `Run eslint — fix` en `Actions On Save`.





Documentación para consultar cualquier duda:
- https://medium.com/@bhavinmatariya99/painless-migration-of-tslint-to-eslint-angular-b25da240320c
- https://dev.to/alexcamachogz/haz-tu-codigo-de-angular-elegante-con-eslint-y-prettier-1p7h
- https://itnext.io/configure-prettier-and-eslint-with-angular-e7b4ce979cd8
- https://gist.github.com/eneajaho/17bbcf71c44eabf56d404b028572b97b
- https://timdeschryver.dev/blog/be-proactive-when-you-join-an-angular-project#git-hooks
- https://itnext.io/angular-with-eslint-prettier-husky-6581ecd66fbb
- https://typicode.github.io/husky/getting-started.html
- https://scottsauber.com/2021/06/01/using-husky-git-hooks-and-lint-staged-with-nested-folders/
- https://timdeschryver.dev/blog/how-to-disable-githooks-in-an-azure-devops-yaml-pipeline