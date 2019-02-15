# Servicios
## getEmpresas
#### Objetivo
Obtener todas las empresas

#### Url 
    http://localhost:1000/empresa/getEmpresas

#### Request
NA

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
Actualiza la Empresa

#### Url 
    http://localhost:1000/empresa/deleteEmpresa
#### Request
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