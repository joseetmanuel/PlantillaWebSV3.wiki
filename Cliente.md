# Servicios
## getClientes
#### Objetivo
Obtener todos los Clientes

#### Url 
    http://localhost:1000/cliente/getClientes

#### Request
NA

### Ejemplo de una petición mediante postman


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
Elimina un Cliente

#### Url 
    http://localhost:1000/cliente/deleteCliente
#### Request
```
{
  "idCliente": int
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






## getContratos
#### Objetivo
Obtener todos los Contratos

#### Url 
    http://localhost:1000/cliente/getContratos

#### Request
NA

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