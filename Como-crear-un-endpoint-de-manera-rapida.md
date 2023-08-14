Para crear un endpoint tenemos que implementar una serie de logica por detras, para eso lo veremos en los sigueintes pasos

1. Crear entidad
1. Crear repositorio
1. Crear servicio
1. Crear enpoint


### Crear una entidad

En la carpeta _src/core/entities_ crearemos una nueva entidad para este ejemplo sera usuario

```typescript
import { z } from 'zod'

export const UserSchema = z.object({
    id: z.string().default(''),
    name: z.string({ required_error: 'name requerido' }),
    lastName: z.string({ required_error: 'lastName requerido' }),
    email: z.string({ required_error: 'email requerido' }).email(),
})

export type User = z.infer<typeof UserSchema>
```

Nota: se esta usando la [Libreria zod](https://zod.dev/) para la validacion de datos y creacion de entidades

Apartir de esta entidad crearemos un DTO (data transfer object) para la creacion del usuario

```typescript
export const CreateUserSchema = UserSchema.omit({
    id: true,
})

export type CreateUser = z.infer<typeof CreateUserSchema>
```


y ahora solo faltaria crear la entidad para mongo. para eso la crearemos en la ruta _src/adapters/config/mongo/schemas_ y lo crearemos de la siguiente manera

```typescript
import { User } from 'core/entities/user.entity'
import { Document, Schema, model } from 'mongoose'

export interface UserDocument extends User, Document {
    id: string
}

export const userSchema = new Schema<UserDocument>(
    {
        name: {
            type: String,
        },
        lastName: {
            type: String,
        },
        email: {
            type: String,
        },
    },
    { timestamps: {} }
)

export const UserModel = model<UserDocument>('user', userSchema)

export const UserParser = ({
    _doc: { _id, __v, ...restDataUser },
}: any): User => ({
    ...restDataUser,
    id: _id.toString(),
})

```

**NOTA: como puedes ver estamos usando la entidad type que hicimos con zod para definir la entidad de mongoose**


### Crear Repositorio

Para crear un repositorio para insertar datos a mongodb desarrollamos una herramienta que nos hace de una manera facil la creacion de repositorios hacia mongo, para esto solo tendremos que ir al archivo _src/adapters/repositories/index.ts_


agregar en la interfaz de repositorios al usuario

```typescript
export interface Repositories {
    userModel: MongoDBRepository<UserDocument>
}
```
el userDocument es el definido en el schema de mongo

Dentro de la funcion getRepositories inicializar el repositorio con la entidad 

```typescript
    const orderModel = new MongoDBRepository<OrderDocument>(
        'order',
        orderSchema
    )

```

y como ultimo devolver el repositorio iniciado

```typescript
    return {
        userModel
    }
```
