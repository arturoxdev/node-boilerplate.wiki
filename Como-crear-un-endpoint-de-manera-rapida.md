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


### Crear Servicio

Ahora ya estamos listos para agregar la logica del negocio, para esto crearemos un user.service dentro de la carpeta _src/core/services_

```
import { User } from '../entities/user.entity'
import { Repositories } from 'adapters/repositories'
import { CoreError } from 'core/utils/Errors'
import { ILogger } from 'logger/Logger'

export class UserService {
    constructor(
        private readonly logger: ILogger,
        private readonly repositories: Repositories
    ) {}

    async create(user: CreateUser, wallet: boolean = false) {
        const log = this.logger.child({ function: 'save' })
        log.info('creating user')
        const userExists = await this.repositories.userModel.searchOne({
            email: user.email,
        })
        if (userExists) {
            log.error({ user }, 'usuario existente')
            throw new CoreError('ALREADY_EXIST', `El usuario ya existe`)
        }
        const newUser = await this.repositories.userModel.create({
            ...user
        })
        return newUser
    }

}

```

una vez creado lo agregamos al index.ts dentro de la misma carpeta de services

```
import { UserService } from './user.service'
import { Repositories } from 'adapters/repositories'
import { ILogger } from 'logger/Logger'

export interface Services {
    user: UserService
}
export const getServices = (
    logger: ILogger,
    repository: Repositories
): Services => {
   
    const user = new UserService(logger, repository)
 
    return {      
        user,
    }
}

```

y listo ahora podremos usarlo en nustros controladores

### Enpoint

Ahora como ultimo paso crearemos un enpoint, para esto iremos a la carpeta _src/adapter/routes_ y crearemos una carpeta _user/createUser.ts_ y agregaremos el sigueinte codigo

```
import { taggedEndpointsFactory } from 'adapters/config/http/EndpointFactory'
import { services } from 'app'
import { UserSchema } from 'core/entities/user.entity'
import { withMeta } from 'express-zod-api'

export const userCreate = taggedEndpointsFactory.build({
    tag: 'users',
    method: 'post',
    shortDescription: 'Creacion de usuarios',
    description: 'Creacion de usuarios',
    input: withMeta(CreateUser),
    output: withMeta(UserSchema),
    handler: async ({ input, options, logger }) => {
        logger.debug('Options1:', options)
        const userCreated = await services.user.create(input, true)
        return userCreated
    },
})

```

Como podemos ver solo necesitamos llamar al servicio y pasarle el input ya que el framework se encargara de validarlos y tiparlos al tipo de dato necesario


Por ultimo agregamos la ruta dentro de _src/adapters/routes/index.ts_


```typescript
import { userCreate } from './user/create'
import { DependsOnMethod, Routing } from 'express-zod-api'

export const routing: Routing = {
    v1: {
        user: {
            '': new DependsOnMethod({
                post: userCreate,
            }),
        },
    },
}

```