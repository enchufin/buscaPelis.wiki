```terminal 
Warning: Failed prop type: The prop `pelisQuery` is marked as required in `ListadoPelis`, but its value is `undefined`. at ListadoPelis
```
## Problemas y Soluciones

1. **`pelisQuery` como `undefined`**:
   - **Problema**: `pelisQuery` estaba siendo pasado como `undefined` al componente `Pelis`.
   - **Solución**: Aseguramos que `pelisQuery` siempre tenga un valor inicial válido en el hook `usePelis`.

2. **Propiedades de `pelisQuery`**:
   - **Problema**: Intentar acceder a `pelisQuery.respuestaPeli` cuando `pelisQuery` es `undefined`.
   - **Solución**: Manejar el caso en que `pelisQuery` sea `undefined` antes de pasarla al componente `Pelis`.

## Cambios Realizados

### En `src/hooks/usePelis.js`

Aseguramos que `pelisQuery` siempre tenga un valor inicial válido:

```js
import { useState } from 'react'
import { buscaPelis } from '../services/buscaPelis.js'

export default function usePelis ({ query }) {
  const [pelisQuery, setPelisQuery] = useState({
    respuestaPeli: [],
    loading: false,
    error: null
  })

  const getPelis = async () => {
    setPelisQuery(prevState => ({
      ...prevState,
      loading: true
    }))
    try {
      const pelis = await buscaPelis({ query })
      setPelisQuery({
        respuestaPeli: pelis || [],
        loading: false,
        error: null
      })
    } catch (error) {
      setPelisQuery({
        respuestaPeli: [],
        loading: false,
        error: error.message
      })
    }
  }

  return { pelisQuery, getPelis }
} 
```

En App.jsx para evitar errores en el caso de que pelisQuery sea indefinida antes de pasarsela al componente Pelis la evaluamos  

```js 
{pelisQuery && <Pelis pelisQuery={pelisQuery} />}
```

Posteriormente al incorporar el mensaje de loading en App.jsx ya controlaba la existencia inicial de pelisQuery con pelisQuery.loading y como ya se controlaba la nulidad en el hook una vez ejecutada la query (respuestaPeli: pelis || [ ] ,) ... 

```js
{pelisQuery.loading ? 
	<h3>cargando ...</h3> : 
	<Pelis pelisQuery={pelisQuery} />
}
```  