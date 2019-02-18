# Servicios
## getEmpresas
#### Objetivo
Obtener todas las empresas

#### Url 
    http://localhost:1000/empresa/getEmpresas

#### Request
NA

### Ejemplo de una petición mediante postman.

![](http://189.204.141.199:8080/mediawiki/images/9/90/GetEmpresas.PNG)

#### Response
```
{
    "error": "",
    "excepcion": "",
    "recordsets": [[{Datos de las empresas}]]
}
```

## getEmpresaPorRfc
#### Objetivo
Obtener a una empresa por Rfc

#### Url 
    http://localhost:1000/empresa/getEmpresaPorRfc?rfcEmpresa=1

#### Request
NA

### Ejemplo de una petición mediante postman.

![](http://189.204.141.199:8080/mediawiki/images/a/a1/GetEmpresaPorRfc.PNG)

#### Response
```
{
    "error": "",
    "excepcion": "",
    "recordsets": [[{Datos de la empresa}]]
}
```

## postInsertaEmpresa
#### Objetivo
Insertar una Empresa

#### Url 
    http://localhost:1000/empresa/postInsertaEmpresa
#### Request
En el body debe mandarse los siguientes parametros.

| Nombre|Obligatorio| Tipo de dato|Descripción|
| --- |--- |--- | --- |
| rfcEmpresa | true | string | Rfc de la Empresa |
| razonSocial | true | string | Razon Social de la empresa |
| nombreComercial | true | string | Nombre Comercial de la empresa | 
| activo | true | bit | Estatus de la empresa |
| idBPRO | true | int | ERP del grupo de la empresa |
| idUsuario | true | int | Id Usuario de la empresa |

### Ejemplo de una petición mediante postman.

![](http://189.204.141.199:8080/mediawiki/images/c/c1/PostInsertaEmpresa.PNG)

```
{
	"rfcEmpresa": string,
	"razonSocial": string,
	"nombreComercial": string,
	"activo": bit,
	"idBPRO": int,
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

## putActualizaEmpresa
#### Objetivo
Actualiza la Empresa

#### Url 
    http://localhost:1000/empresa/putActualizaEmpresa
#### Request
En el body debe mandarse los siguientes parametros.

| Nombre|Obligatorio| Tipo de dato|Descripción|
| --- |--- |--- | --- |
| rfcEmpresa | true | string | Rfc de la Empresa  que se va a actualizar |
| razonSocial | true | string | Razon Social de la empresa |
| nombreComercial | true | string | Nombre Comercial de la empresa | 
| activo | true | bit | Estatus de la empresa |
| idBPRO | true | int | ERP del grupo de la empresa |
| idUsuario | true | int | Id Usuario de la empresa |

### Ejemplo de una petición mediante postman.

![](http://189.204.141.199:8080/mediawiki/images/1/13/PutActualizaEmpresa.PNG)

```
{
  "rfcEmpresa": string,
  "razonSocial": string,
  "nombreComercial": string,
  "activo": int,
  "idBPRO": int,
  "idUsuario": int
}
```

#### Response
```
{
    "error": "",
    "excepcion": "",
    "recordsets": [[{Datos de la empresa}]]
}
```

## deleteEmpresa
#### Objetivo
Elimina una Empresa

#### Url 
    http://localhost:1000/empresa/deleteEmpresa
#### Request
| Nombre|Obligatorio| Tipo de dato|Descripción|
| --- |--- |--- | --- |
| rfcEmpresa | true | string | Rfc de la empresa a eliminar |

### Ejemplo de una petición mediante postman.

![](http://189.204.141.199:8080/mediawiki/images/8/82/DeleteEmpresa.PNG)

```
{
   "rfcEmpresa": string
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