
<img src='https://github.com/user-attachments/assets/fbf23a93-0000-4908-b04f-b812f384fbbb' width="600" />


En React, las `prop validations` ayudan a asegurar que los componentes reciban las propiedades (`props`) en el tipo y formato correctos. Estas validaciones son útiles para evitar errores en tiempo de ejecución y mejorar la legibilidad del código. A continuación se explica cómo implementarlas utilizando `PropTypes`.


## 1. Instalación de PropTypes

Si `prop-types` no está ya instalado, puedes agregarlo con:

```bash
npm install prop-types
```

## 2. Importar PropTypes

Importa `PropTypes` en el archivo del componente:

```javascript
import PropTypes from 'prop-types';
```

## 3. Definir `propTypes` en el Componente

Agrega las validaciones para cada `prop` dentro de la propiedad `propTypes` del componente. Esto indica el tipo de datos esperado para cada `prop`, y si es requerido.

### Ejemplo 1: Propiedades Básicas

```javascript
function MiComponente({ titulo, edad, items }) {
  return (
    <div>
      <h1>{titulo}</h1>
      <p>Edad: {edad}</p>
      <ul>
        {items.map((item, index) => (
          <li key={index}>{item}</li>
        ))}
      </ul>
    </div>
  );
}

MiComponente.propTypes = {
  titulo: PropTypes.string.isRequired,   // `titulo` es un string requerido
  edad: PropTypes.number,                // `edad` es un número opcional
  items: PropTypes.arrayOf(PropTypes.string).isRequired,  // `items` es un array de strings requerido
};
```

### Ejemplo  2: Propiedades con Estructura Compleja

Si una `prop` es un objeto con una estructura específica, utiliza `PropTypes.shape` para definir el esquema.

```javascript
function DetallesUsuario({ usuario }) {
  return (
    <div>
      <h2>{usuario.nombre}</h2>
      <p>Email: {usuario.email}</p>
    </div>
  );
}

DetallesUsuario.propTypes = {
  usuario: PropTypes.shape({
    nombre: PropTypes.string.isRequired,
    email: PropTypes.string.isRequired,
    edad: PropTypes.number,
  }).isRequired,
};
```
## 4. Validaciones de Arrays de Objetos

Para validar un array de objetos con una estructura específica, combina `arrayOf` y `shape`:

```javascript
function ListaProductos({ productos }) {
  return (
    <ul>
      {productos.map((producto) => (
        <li key={producto.id}>{producto.nombre}</li>
      ))}
    </ul>
  );
}

ListaProductos.propTypes = {
  productos: PropTypes.arrayOf(
    PropTypes.shape({
      id: PropTypes.string.isRequired,
      nombre: PropTypes.string.isRequired,
      precio: PropTypes.number,
    })
  ).isRequired,
};
```


## 5. Propiedades Opcionales y Valores por Defecto

Para indicar que una `prop` es opcional, simplemente omite `.isRequired`. Puedes también definir valores por defecto con `defaultProps`:

```javascript
function Boton({ label, color }) {
  return <button style={{ color }}>{label}</button>;
}

Boton.propTypes = {
  label: PropTypes.string.isRequired,
  color: PropTypes.string,
};

Boton.defaultProps = {
  color: 'blue',  // Valor por defecto
};
```

## Resumen

1. **Importa** `PropTypes` en el archivo.
2. **Define `propTypes`** en el componente para cada `prop` necesaria.
3. **Usa `isRequired`** para indicar que una `prop` es obligatoria.
4. **Utiliza `defaultProps`** para establecer valores por defecto para propiedades opcionales.
