La aplicación fue desarrollada con el framework [remix](https://remix.run/) corriendo sobre [Cloudflare Workers](https://workers.cloudflare.com/)

- https://remix-cloudflare-workers.santiagojs.workers.dev/
- https://remix-cloudflare-workers.santiagojs.workers.dev/api
- https://remix-cloudflare-workers.santiagojs.workers.dev/api/category_tree

## Instalación

```sh
git clone https://gitlab.com/SantiagoSantana/productos
cd productos
npm install
npm run dev
```

Durante desarrollo corren dos procesos:

- El server de Miniflare (miniflare es un entorno local para Cloudflare Workers)
- El server de desarrollo de Remix

Una vez ejecutados los comandos anteriores el servicio debería estar disponible en [localhost:8787](localhost:8787)

## Deployment

Es necesaria la tool [wrangler](https://developers.cloudflare.com/workers/cli-wrangler) para construir y hacer el deploy de la aplicación hacia Cloudflare Workers.

Las instrucciones para instalarla se encuentran en [the installation guide](https://developers.cloudflare.com/workers/cli-wrangler/install-update).
También es necesario [autenticar la CLI con cloudflare](https://developers.cloudflare.com/workers/cli-wrangler/authentication).

Una vez hecho esto se puede ejecutar el siguiente comando para hacer el deploy

```sh
npm run deploy
```

El deploy se realiza de forma automática en un pipeline de Gitlab CI https://gitlab.com/SantiagoSantana/productos/-/ci/editor.

## Partes realizadas del challenge

Al acceder a la ruta principal `/` se puede ver la grilla de productos. Los datos que proveen esta grilla se pueden observar en el path `/api` (este path recibe los mismos query params que https://github.com/Aerolab/challenge#productos).

Al acceder a la ruta `/api/category_tree` se puede obtener el árbol de categorías.

- Los productos cargan en un infinite scrolling.
- Funcionan los botones agregar y restar productos al carrito. Cada operación se guarda en local storage y se recupera al recargar la página
- Los botones de agregar y restar solo fuerzan un rerender del producto correspondiente (en realidad del componente `Buttons` en cada producto) y del header. Fue uno de los principales motivos por los que elegí usar `jotai` en lugar de context.
- La api trae solo los productos recientes (aquellos que han sido actualizados el último mes) y el precio en dólares en cada producto.
- El sitio hace deploy automático en cloudflare workers en cada push, también se corre `eslint` y `tsc` en cada ejecución al pipeline previo a realizar el deploy. Hay otro job para la instalación de dependencias que se ejecuta cada vez que cambia `package-lock.json` y guarda `node_modules` en la caché de gitlab
- Se usa `webp` cuando esta disponible (picture con srcset), no noté que se encuentre disponible el formato `avif`. Se añade el header `Cache-Control` a las imgs para evitar que el browser las cargué cada vez que se ingresa a la página
- Se cargan los productos desde https://challenge-api.aerolab.co/slow/products
- Los productos se cachean en kv (https://developers.cloudflare.com/workers/learning/how-kv-works) por una hora
- Hubo un intento de cachear los productos en el CDN usando el header `Cache-Control`, pero dado que los Cloudflare Workers se encuentran antes del CDN (una request a un worker no llega al CDN) el header solo es respetado por el browser.  
Se puede cachear desde los cloudflare workers usando la Cache API pero no se encuentra disponible en dominios `*.workers.dev` (todas las operaciones sobre la caché en estos subdominios son ignoradas https://developers.cloudflare.com/workers/runtime-apis/cache)
- La ruta `/api/category_tree` trae el árbol de categorías
- Me falto hacer un service worker para que la página funcione offline, tenía pensado tomar prestada la implementación de este artículo https://sergiodxa.com/articles/using-service-workers-with-remix pero no llegué a hacerlo.

## Estructura de la app

Todo el código fuente que no es propio del framework o de cloudflare workers se encuentra en el path `app`

- app
  - components: componentes de react que se usan en las rutas
    - `Header`
    - `Products`
    - `Product`
  - routes: rutas de la app, matchean con pathnames (https://remix.run/docs/en/v1/api/conventions#basic-routes)
    - `index.tsx`: ruta principal de la app, carga la página principal que contiene el html con todos los productos
    - `$productId.tsx`: carga la imagen del producto correspondiente, esta ruta existe para poder tener control sobre los headers, actúa como un proxy de `https://challenge-api.aerolab.co/static/products/{productId}`
    - `/api`: contiene las rutas de la api
      - `index.ts`: trae los productos
      - `category_tree.ts`: trae el árbol de categorías
  - services: contienen la lógica principal de la aplicación, las rutas solicitan datos a los servicios
    - `getCotization.ts`: obtiene la cotización del dólar
    - `getProducts.ts`: obtiene los productos
    - `getCategories.ts`: obtiene las categorías
  - `atoms.ts`: atómos de `jotai`, proveen de estado global a la app
  - `constants.tsx`: constantes que se usan a lo largo de la app
  - `entry.client.tsx`: punto de entrada al cliente de remix, hidrata los componentes con la data que llega del server
  - `entry.server.tsx`: punto de entrada al server de remix, posibilita SSR hidratando todos los componentes de react y renderizandolo como html
  - `root.tsx`: componente padre de todas las rutas (https://remix.run/docs/en/v1/api/conventions#root-layout-route), se debe empezar mirando desde la función `App` que carga el documento y el layout.