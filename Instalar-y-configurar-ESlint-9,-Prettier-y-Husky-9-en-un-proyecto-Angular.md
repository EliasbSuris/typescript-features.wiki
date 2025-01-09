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

Lo mejor que podemos hacer es copiar la carpeta `.husky` de un proyecto que cumpla el punto `La carpeta de Git y el package.json comparten el mismo directorio` y pegar dicha carpeta dentro del directorio dónde esté la carpeta `.git`.

Una vez hecho esto modificamos el `package.json` a mano y añadimos el siguiente script:
```
"prepare": "cd .. && husky"
```
En este caso suponemos que entre la carpeta dónde se encuentra el `package.json` y la carpeta dónde hemos pegado la carpeta `.husky`, solo hay 1 nivel de diferenfcia (por eso el cd ..). El objetivo es que al ejecutar `npm i` se ejecute el comando `prepare` y este comando ejecute husky.

