# Bienvenidos a la wiki del koilerplate

La idea de este framework es que sea lo mas rapido posible para lograr bajar el time to market


La estructura del repositorio es la siguiente

```
src/
├── adapters/
│   ├── routes/
│   │   ├── OrderController.ts
│   │   └── ...
│   └── repositories/
│       ├── OrderRepository.ts
│       └── ...
├── core/
|   |			
│   ├── entities/
│   │   ├── Order.ts
│   │   └── ...
│   ├── repositories/
│   │   ├── OrderRepository.ts
│   │   └── ...
│   └── services/
│       ├── OrderService.ts
│       └── ...
└── main.ts
```

Tendremos dos carpetas base core y adapters

#### Core

Es una carpeta donde contendremos toda la logica del negocio la cual tiene 3 carpetas cada una razon de ser

- Entities: son las entidades base del core del negocio
- Services: es donde queda almacenada toda la logica del negocio
- Repositories: son interfaces que son usadas para definir la manera de consultar o modificar datos

#### Adapters

En esta carpeta encontraremos la zona donde podremos definir de la entrada y salida de los datos

- Routes: es la definicion de las rutas de la api
- Repositorio: Definomos la manera a guardar o consultar los datos tomando en cuenta la implementacion desde core
