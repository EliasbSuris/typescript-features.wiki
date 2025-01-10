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

El comando `npx husky init` no va a funcionar, por lo que será necesario realizar una instalación manual.

Añadimos al `package.json` el siguiente script:
```
"prepare": "cd .. && husky"
```
En este caso suponemos que entre la carpeta dónde se encuentra el `package.json` y la carpeta dónde hemos pegado la carpeta `.husky`, solo hay 1 nivel de diferenfcia (por eso el cd ..). El objetivo es que al ejecutar `npm i` se ejecute el comando `prepare` y este comando ejecute husky.

Lanzamos un `npm install` para confirmar que el prepare está funcionando correctamente.

## Crear Nuevos Hooks:

Podemos o bien crear el fichero con el nombre correspondiente al hook manualmente dentro de la carpeta `.husky` o ejecutar el comando:
```
echo "script_content" > .husky/hook_name
```
