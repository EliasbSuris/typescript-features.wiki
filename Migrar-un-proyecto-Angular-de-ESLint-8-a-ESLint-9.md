La versión 9 de ESLint trae consigo una nueva forma de configuración llamada **Flat Config** que complica bastante la migración del proyecto Angular, porque también han cambiado bastantes paquetes necesarios para aplicar ESLint a un proyecto Angular con typescript `angular-eslint` y `typescript-eslint`.

Hasta ESLint 8, eran necesarios varios paquetes de `angular-eslint` para poder hacer funcionar ESLint en Angular, por ejemplo un proyecto con Angular 18 necesitaba:
```
    "@angular-eslint/builder": "18.1.0",
    "@angular-eslint/eslint-plugin": "18.1.0",
    "@angular-eslint/eslint-plugin-template": "18.1.0",
    "@angular-eslint/schematics": "18.1.0",
    "@angular-eslint/template-parser": "18.1.0",
```

En cuanto a `typescript-eslint` eran necesarios los siguientes paquetes:
```
    "@typescript-eslint/eslint-plugin": "^7.16.1",
    "@typescript-eslint/parser": "^7.16.1",
```

Esto hacía un poco engorrosa la actualización a nuevas versiones, además de tener el package.json plagado de paquetes simplemente por aplicar un linter.

Aprovechando el cambio tan grande que ha sido ESLint 9, los equipos detrás de `angular-eslint` y `typescript-eslint` han decidido "comprimir" todo en un único paquete para angular y otro para typescript. 

Por tanto con ESLint 9 para `angular-eslint` necesitamos instalar el paquete:
```
    "angular-eslint": "18.3.0",
```

Y para `typescript-eslint`:
```
    "typescript-eslint": "8.3.0"
```

El resto de paquetes necesarios para integrarse con `prettier` siguen siendo los mismos:
```
    "eslint-config-prettier": "^9.1.0",
    "eslint-plugin-prettier": "^5.2.1",
    "prettier": "^3.3.3",
```

