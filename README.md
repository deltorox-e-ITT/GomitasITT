# Gomitas

Página para vender bolsas de gomitas en la escuela. Los pedidos llegan por WhatsApp.

**En línea:** [https://biotde.github.io/gomitas/](https://deltorox-e-itt.github.io/GomitasITT/)

## Qué hay aquí

| Archivo | Qué es |
|---|---|
| `index.html` | Todo: la página, los estilos, el panel de edición y los datos de los productos. |

Un solo archivo a propósito. No hay servidor, no hay base de datos, no hay que instalar nada.

## Cómo cambiar precios, gramos o productos

1. Abre la página con `#editar` al final de la dirección:
   `https://biotde.github.io/gomitas/#editar`
2. Cambia lo que necesites. La tienda de abajo se actualiza mientras escribes.
3. Pica **Copiar datos**.
4. En `index.html`, busca el bloque `<script type="application/json" id="datos">` y reemplaza
   todo lo que está entre esas etiquetas por lo que copiaste.
5. Haz commit. GitHub Pages actualiza la página sola en un minuto o dos.

Si te saltas el paso 4, los cambios se pierden al recargar. El panel edita en el navegador,
no guarda en el repo.

> El `#editar` no es seguridad: cualquiera que lo sepa puede abrir el panel. Lo único que
> logra es editar su propia copia en pantalla — no puede tocar la página publicada.

### Marcar algo como agotado

En el panel, palomea **Se acabó** en esa bolsa. Se sigue viendo pero sin botón de agregar.
Sirve para no estar borrando y volviendo a escribir el producto.

## El número de WhatsApp

Vive en el mismo bloque de datos, en `"whatsapp"`. Formato: `52` + lada + número, todo
pegado, sin `+`, sin espacios y sin guiones. También se puede cambiar desde el panel.

## Cómo publicarla

Settings → Pages → Source: *Deploy from a branch* → rama `main`, carpeta `/ (root)`.
El archivo se tiene que llamar `index.html` para que cargue como página principal.

## Pendientes

- [ ] Fotos de las bolsas en las tarjetas
- [ ] QR con la liga, para pegarlo en las mesas
- [ ] Charolas para cumpleaños (en pausa, primero las bolsas)
- [ ] Que el panel guarde solo con la API de GitHub, como el catálogo de Dieselis
