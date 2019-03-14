# Servicios
## getClientes
#### Objetivo
Obtener todos los Clientes

#### Url 
    http://localhost:1000/cliente/getClientes

#### Request
NA

### Ejemplo de una petición mediante postman

![](http://189.204.141.199:8080/mediawiki/images/thumb/c/c2/GetClientes.PNG/1200px-GetClientes.PNG)

#### Response
```
{
  "error": "",
  "excepcion": "",
  "recordsets": [[{Datos de los Clientes}]]
}
```

## getClientePorId
#### Objetivo
Obtener a un cliente por idCliente

#### Url 
    http://localhost:1000/cliente/getClientePorId?idCliente=1

#### Request
NA

### Ejemplo de una petición mediante postman

![](http://189.204.141.199:8080/mediawiki/images/a/a2/GetClientePorId.PNG)

#### Response
```
{
  "error": "",
  "excepcion": "",
  "recordsets": [[{Datos del Cliente}]]
}
```

## postInsertaCliente
#### Objetivo
Insertar un Cliente

#### Url 
    http://localhost:1000/cliente/postInsertaCliente
#### Request
En el body debe mandarse los siguientes paraetros.

| Nombre|Obligatorio| Tipo de dato|Descripción|
| --- |--- |--- | --- |
| nombre | true | string | Nombre del Cliente |
| activo | true | bit | Status del Cliente |
| rfcEmpresa | true | string | Rfc de la empresa |
| idUsuario | true | int | Id del usuario |

### Ejemplo de una petición mediante postman

![](http://189.204.141.199:8080/mediawiki/images/d/df/PostInsertaCliente.PNG)

```
{
  "nombre":  string,
  "activo":  bit,
  "rfcEmpresa":  string,
  "idUsuario":  int
}
```

#### Response
```
{
"error": "",
    "excepcion": "",
    "recordsets": [
        [
            {
                "result": "Insertado"
            }
        ]
    ]
}
```

## putActualizaCliente
#### Objetivo
Actualiza un Cliente

#### Url 
    http://localhost:1000/cliente/putActualizaCliente
#### Request
En el body debe mandarse los siguientes paraetros.

| Nombre|Obligatorio| Tipo de dato|Descripción|
| --- |--- |--- | --- |
| idCliente | true | int | id del Cliente a actualizar |
| nombre | true | string | Nombre del Cliente |
| activo | true | bit | Status del Cliente |
| rfcEmpresa | true | string | Rfc de la empresa |
| idUsuario | true | int | Id del usuario |

### Ejemplo de una petición mediante postman.

![](http://189.204.141.199:8080/mediawiki/images/e/e9/PutActualizaCliente.PNG)

```
{
  "idCliente": int,
  "nombre":  string,
  "activo":  bit,
  "rfcEmpresa":  string,
  "idUsuario":  int
}
```

#### Response
```
{
  "error": "",
  "excepcion": "",
  "recordsets": [[{Datos del Cliente}]]
}
```

## deleteCliente
#### Objetivo
Elimina un Cliente o varios Clientes

#### Url 
    http://{server}:{port}/cliente/deleteCliente?data='<Ids><idCliente>20</idCliente></Ids>'
#### Request
Recibe por la url el id del cliente(s) que se van a eliminar.

| Nombre|Obligatorio| Tipo de dato|Descripción|
| --- |--- |--- | --- |
| idCliente | true | int | Id del cliente que se va a eliminar |

###  Ejemplo de una petición mediante postman.

![](http://189.204.141.199:8080/mediawiki/images/b/b5/DeleteClientes.PNG)

#### Response
```
{
    "error": "",
    "recordsets": [
        [
            {
                "ok": "Eliminado"
            }
        ]
    ]
}
```






## getContratos
#### Objetivo
Obtener todos los Contratos

#### Url 
    http://localhost:1000/cliente/getContratos

#### Request
NA

### Ejemplo de una petición mediante postman.

![](http://189.204.141.199:8080/mediawiki/images/a/a9/GetContratos.PNG)

#### Response
```
{
  "error": "",
  "excepcion": "",
  "recordsets": [[{Datos de los Contratos}]]
}
```

## getContratoPorNumero
#### Objetivo
Obtener a un contrato por numeroContrato

#### Url 
    http://localhost:1000/cliente/getContratoPorNumero?numeroContrato=1

#### Request
NA

### Ejemplo de una petición mediante postman.

![](http://189.204.141.199:8080/mediawiki/images/4/4b/GetContratoPorNumero.PNG)

#### Response
```
{
  "error": "",
  "excepcion": "",
  "recordsets": [[{Datos del Contrato}]]
}
```

## postInsertaContrato
#### Objetivo
Insertar un Contrato

#### Url 
    http://localhost:1000/cliente/postInsertaContrato
#### Request
En el body debe mandarse los siguientes parametros.

| Nombre|Obligatorio| Tipo de dato|Descripción|
| --- |--- |--- | --- |
| idCliente | true | int | id del Cliente |
| numeroContrato | true | string | Numero del contrato (PK) |
| descripcion | true | string | Descripción del contrato |
| fechaInicio | true | datetime | Fecha de inicio del contrato |
| fechaFin | true | datetime | Fecha de termino del contrato |
| activo | true | bit | Estatus del contrato |
| idUsuario | true | int | Id del usuario |

### Ejemplo de una petición mediante postman.

![](http://189.204.141.199:8080/mediawiki/images/9/9c/PostInsertaContrato.PNG)

```
{
  "idCliente": int,
  "numeroContrato": string,
  "descripcion": string,
  "fechaInicio": datetime,
  "fechaFin": datetime,
  "activo": bit,
  "idUsuario": int
}
```

#### Response
```
{
"error": "",
    "excepcion": "",
    "recordsets": [
        [
            {
                "result": "Insertado"
            }
        ]
    ]
}
```

## putActualizaContrato
#### Objetivo
Actualiza un Contrato

#### Url 
    http://localhost:1000/cliente/putActualizaContrato
#### Request
En el body debe mandarse los siguientes parametros.

| Nombre|Obligatorio| Tipo de dato|Descripción|
| --- |--- |--- | --- |
| idCliente | true | int | id del Cliente |
| numeroContrato | true | string | Numero del contrato que se va a actualizar |
| descripcion | true | string | Descripción del contrato |
| fechaInicio | true | datetime | Fecha de inicio del contrato |
| fechaFin | true | datetime | Fecha de termino del contrato |
| activo | true | bit | Estatus del contrato |
| idUsuario | true | int | Id del usuario |

### Ejemplo de una petición mediante postman.

![](http://189.204.141.199:8080/mediawiki/images/6/65/PutActualizaContrato.PNG)

```
{
  "idCliente": int,
  "numeroContrato": string,
  "descripcion": string,
  "fechaInicio": datetime,
  "fechaFin": datetime,
  "activo": bit,
  "idUsuario": int
}
```

#### Response
```
{
  "error": "",
  "excepcion": "",
  "recordsets": [[{Datos del Contrato}]]
}
```

## deleteContrato
#### Objetivo
Elimina un Contrato

#### Url 
    http://localhost:1000/cliente/deleteContrato
#### Request
En el body debe mandarse los siguientes parametros.

| Nombre|Obligatorio| Tipo de dato|Descripción|
| --- |--- |--- | --- |
| numeroContrato | true | string | numero del contrato que se va a eliminar |

### Ejemplo de una petición mediante postman.

![](http://189.204.141.199:8080/mediawiki/images/b/bc/DeleteContrato.PNG)

```
{
  "numeroContrato": string
}
```

#### Response
```
{
  "error": "",
  "excepcion": "",
  "recordsets": [[{Eliminado}]]
}
```










## getClienteEntidad
#### Objetivo
Obtener todos los ClienteEntidad

#### Url 
    http://localhost:1000/cliente/getClienteEntidad

#### Request
NA

### Ejemplo de una petición mediante postman.

![](http://189.204.141.199:8080/mediawiki/images/3/32/GetClienteEntidadN.PNG)

#### Response
```
{
  "error": "",
  "excepcion": "",
  "recordsets": [[{Datos de los ClienteEntidad}]]
}
```

## getClienteEntidadPorRfc
#### Objetivo
Obtener a un cliente entidad por rfcClienteEntidad

#### Url 
    http://localhost:1000/cliente/getClienteEntidadPorRfc?rfcClienteEntidad=1

#### Request
NA

### Ejemplo de una petición mediante postman.

![](http://189.204.141.199:8080/mediawiki/images/8/89/GetClienteEntidadPorRfc.PNG)

#### Response
```
{
  "error": "",
  "excepcion": "",
  "recordsets": [[{Datos del ClienteEntidad}]]
}
```

## postInsertaClienteEntidad
#### Objetivo
Insertar un Cliente Entidad

#### Url 
    http://localhost:1000/cliente/postInsertaClienteEntidad
#### Request
En el body debe mandarse los siguientes parametros.

| Nombre|Obligatorio| Tipo de dato|Descripción|
| --- |--- |--- | --- |
| idCliente | true | int | id del cliente |
| rfcClienteEntidad | true | string | rfc del cliente entidad |
| razonSocial | true | string | Razón social del cliente entidad |
| nombreComercial | true | string | Nombre comercial del cliente entidad |
| idTipoPersona | true | int | id del tipo de persona cliente entidad |
| idLogo | true | int | id Logo cliente entidad |
| personaContacto | true | string | Contacto de Cliente entidad |
| telefono | true | string | Telefono de cliente entidad |
| email | true | string | Correo del Cliente Entidad |
| pais | true | string | Pais del cliente entidad |
| estado | true | string | Estado del Cliente entidad |
| ciudad | true | string | Ciudad del Cliente entidad |
| delegacion | true | string | Delegación del Cliente entidad |
| colonia | true | string | Colonia del Cliente entidad |
| calle | true | string | Calle del Cliente entidad |
| numInt | true | string | Numero interior del Cliente entidad |
| numExt | true | string | Numero exterior del Cliente entidad |
| cp | true | string | Codigo Postal del Cliente entidad |
| activo | true | bit | Estatus del Cliente entidad |
| idUsuario | true | int | id Usuario del Cliente entidad |

### Ejemplo de una petición mediante postman.

![](http://189.204.141.199:8080/mediawiki/images/5/5f/PostInsertaClienteEntidad.PNG)

```
{
  "idCliente" : int,
  "rfcClienteEntidad" : string,
  "razonSocial" : string,
  "nombreComercial" : string,
  "idTipoPersona" : int,
  "idLogo"	: int,
  "personaContacto" : string,
  "telefono" : string,
  "email" : string,
  "pais" : string,
  "estado" : string,
  "ciudad" : string,
  "delegacion"	: string,
  "colonia" : string,
  "calle" : string,
  "numInt" : string,
  "numExt" : string,
  "cp"	: string,
  "activo" : bit,
  "idUsuario" : int
}
```

#### Response
```
{
"error": "",
    "excepcion": "",
    "recordsets": [
        [
            {
                "result": "Insertado"
            }
        ]
    ]
}
```

## putActualizaClienteEntidad
#### Objetivo
Actualiza un ClienteEntidad

#### Url 
    http://localhost:1000/cliente/putActualizaClienteEntidad
#### Request
En el body debe mandarse los siguientes parametros.

| Nombre|Obligatorio| Tipo de dato|Descripción|
| --- |--- |--- | --- |
| idCliente | true | int | id del cliente |
| rfcClienteEntidad | true | string | rfc del cliente entidad del que se va a Actualizar |
| razonSocial | true | string | Razón social del cliente entidad |
| nombreComercial | true | string | Nombre comercial del cliente entidad |
| idTipoPersona | true | int | id del tipo de persona cliente entidad |
| idLogo | true | int | id Logo cliente entidad |
| personaContacto | true | string | Contacto de Cliente entidad |
| telefono | true | string | Telefono de cliente entidad |
| email | true | string | Correo del Cliente Entidad |
| pais | true | string | Pais del cliente entidad |
| estado | true | string | Estado del Cliente entidad |
| ciudad | true | string | Ciudad del Cliente entidad |
| delegacion | true | string | Delegación del Cliente entidad |
| colonia | true | string | Colonia del Cliente entidad |
| calle | true | string | Calle del Cliente entidad |
| numInt | true | string | Numero interior del Cliente entidad |
| numExt | true | string | Numero exterior del Cliente entidad |
| cp | true | string | Codigo Postal del Cliente entidad |
| activo | true | bit | Estatus del Cliente entidad |
| idUsuario | true | int | id Usuario del Cliente entidad |

### Ejemplo de una petición mediante postman.

![](http://189.204.141.199:8080/mediawiki/images/d/d4/PutActualizaClienteEntidad.PNG)

```
{
  "idCliente" : int,
  "rfcClienteEntidad" : string,
  "razonSocial" : string,
  "nombreComercial" : string,
  "idTipoPersona" : int,
  "idLogo"	: int,
  "personaContacto" : string,
  "telefono" : string,
  "email" : string,
  "pais" : string,
  "estado" : string,
  "ciudad" : string,
  "delegacion"	: string,
  "colonia" : string,
  "calle" : string,
  "numInt" : string,
  "numExt" : string,
  "cp"	: string,
  "activo" : bit,
  "idUsuario" : int
}
```

#### Response
```
{
  "error": "",
  "excepcion": "",
  "recordsets": [[{Datos del ClienteEntidad}]]
}
```

## deleteClienteEntidad
#### Objetivo
Elimina un ClienteEntidad

#### Url 
    http://localhost:1000/cliente/deleteClienteEntidad
#### Request
En el body debe mandarse los siguientes parametros.

| Nombre|Obligatorio| Tipo de dato|Descripción|
| --- |--- |--- | --- |
| rfcClienteEntidad | true | string | Rfc del cliente entidad a eliminar |

### Ejemplo de una petición mediante postman.

![](http://189.204.141.199:8080/mediawiki/images/e/e5/DeleteClienteEntidad.PNG)

```
{
  "rfcClienteEntidad": string
}
```

#### Response
```
{
  "error": "",
  "excepcion": "",
  "recordsets": [[{Eliminado}]]
}
```