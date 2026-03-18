# shared

Código compartido entre `client` y `server`. Contiene validadores y constantes que deben ser idénticos en ambas capas para garantizar consistencia.

## Por qué existe esta carpeta

La validación del formato GEDO y la definición de roles no pueden vivir solo en el frontend (porque el frontend puede ser evadido) ni duplicarse en backend y frontend (porque las versiones divergen con el tiempo). `shared/` es la única fuente de verdad para esta lógica.

## Contenido

```
shared/
├── validators/
│   └── gedo.js       # Validación del identificador GEDO
└── constants/
    └── roles.js      # Definición de roles del sistema
```

## validators/gedo.js

Valida y parsea el identificador del sistema GEDO (Gestión Documental Electrónica) del Gobierno de Mendoza.

**Formato esperado:** `EX-YYYY-NNNNN-GDEMZA`

| Segmento | Descripción | Ejemplo |
|---|---|---|
| `EX` | Tipo de documento (expediente) | `EX` |
| `YYYY` | Año de creación | `2025` |
| `NNNNN` | Número correlativo (5 dígitos) | `00342` |
| `GDEMZA` | Código del organismo | `GDEMZA` |

```javascript
import { isValidGedo, parseGedo } from '../shared/validators/gedo.js'

isValidGedo('EX-2025-00342-GDEMZA')  // true
isValidGedo('EX-2025-342-GDEMZA')    // false (número sin padding)
isValidGedo('ex-2025-00342-gdemza')  // false (debe ser mayúsculas)
isValidGedo('')                       // false

parseGedo('EX-2025-00342-GDEMZA')
// { tipo: 'EX', anio: 2025, numero: 342, organismo: 'GDEMZA' }
```

## constants/roles.js

Define los roles del sistema como constantes para evitar strings hardcodeados en el código.

```javascript
import { ROLES } from '../shared/constants/roles.js'

ROLES.SUPERADMIN   // 'superadmin'
ROLES.ADMIN        // 'admin'
ROLES.INSPECTOR    // 'inspector'
ROLES.READONLY     // 'readonly'

// Array con todos los roles válidos, útil para validaciones
ROLES.ALL          // ['superadmin', 'admin', 'inspector', 'readonly']
```

## Uso desde client y server

```javascript
// Desde el servidor (CommonJS o ESM según config)
const { isValidGedo } = require('../../shared/validators/gedo')
const { ROLES } = require('../../shared/constants/roles')

// Desde el cliente (importación relativa)
import { isValidGedo } from '../../shared/validators/gedo.js'
import { ROLES } from '../../shared/constants/roles.js'
```

## Criterio para agregar código aquí

Antes de agregar algo a `shared/` verificar que:

1. La lógica es idéntica en frontend y backend (sin condiciones de entorno)
2. No depende de ningún módulo de Node.js (`fs`, `path`, etc.) ni de APIs del navegador (`window`, `document`)
3. Es lógica pura: entrada → salida, sin efectos secundarios