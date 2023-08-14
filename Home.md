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

Core

Es una carpeta donde contendremos toda la logica del codigo
