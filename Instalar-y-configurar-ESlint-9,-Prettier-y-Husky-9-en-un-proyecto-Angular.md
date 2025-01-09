## Añadir Husky:

En primer lugar necesitamos instalar husky como dev dep:
```
npm install --save-dev husky
```

Una vez instalado husky nos encontramos con 2 posibles situaciones.

### 1.- La carpeta de Git y el package.json comparten el mismo directorio:

Simplemente ejecutando:
```
npx husky init
```
Nos debería crear el **pre-commit hook** como ejemplo y modificar el `package.json` añadiendo el script prepare con el siguiente contenido:
```
"prepare": "husky"
```

### 2.- La carpeta de Git y el package.json NO comparten el mismo directorio:

Si el directorio donde se encuentra la carpeta `.git` y el fichero `package.json` **NO** es la misma, podemos usar la herramienta [auto-husky](https://github.com/g-script/auto-husky).

Para ello, primero podemos instalarla globalmente ejecutando:
```
npm install -g auto-husky
```

Una vez instalada, ejecutamos el comando:
```
npx auto-husky -d ./path_to_folder_containing_package_json
```
Ejecutando este comando debería crearnos el **pre-commit hook** como ejemplo y modificar el `package.json` añadiendo el script prepare con un contenido parecido a esto:

```
"prepare": "cd .. && husky install path_to_folder_containing_package_json\\.husky"
```

