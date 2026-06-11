# Componentes Práctica

Actividad N° 1 – Componentes y Ciclo de Vida en Vue.js

## Descripción

Proyecto desarrollado con Vue.js para practicar la comunicación entre componentes mediante props y eventos personalizados, además del uso de hooks del ciclo de vida.

La aplicación implementa la siguiente jerarquía de componentes:

App.vue → Padre.vue → Hijo.vue

## Funcionalidades

* Envío de datos desde el componente Padre al componente Hijo mediante props.
* Comunicación desde el componente Hijo al componente Padre utilizando `$emit`.
* Visualización condicional mediante `v-if`.
* Implementación de hooks del ciclo de vida:

  * mounted()
  * updated()
  * beforeUnmount()

## Ejecución del proyecto

Instalar dependencias:

```bash
npm install
```

Ejecutar la aplicación:

```bash
npm run serve
```

Abrir en el navegador:

```text
http://localhost:8080
```

## Repositorio

https://github.com/Paula-front/componentes-practica

## Tecnologías utilizadas

* Vue 3
* Vue CLI
* Babel
* JavaScript
* HTML
* CSS

## Autor

Paula-front
