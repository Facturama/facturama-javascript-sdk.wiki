# Operaciones generales del CFDI
## Clientes 

### Crear Nuevo Cliente

```javascript
var newClient = 
{
    "Id":"",
    "Rfc": "URE180429TM6",
    "Name": "UNIVERSIDAD ROBOTICA ESPAÑOLA",
    "FiscalRegime": "601",
    "Email": "pruebas@facturama.mx",
    "CfdiUse": "G03",
    "TaxResidence": "65000",
    "NumRegIdTrib": "131494-1055",
    "TaxZipCode": "65000",
    "Address": 
	{
        "Street": "Calle de Pruebas",
        "ExteriorNumber": "123",
        "InteriorNumber": "456",
        "Neighborhood": "COLOMBIA",
        "ZipCode": "65000",
        "Locality": "NUEVO LEON",
        "Municipality": "ANAHUAC",
        "State": "NUEVO LEON",
        "Country": "Mex"
    },
    
};

Facturama.Clients.Create(newClient, function(result)
{   console.log("Creación",result); });
    
```

### Eliminar Cliente

```javascript
client_Id="wHSFXHxZX4Y0Qut34FCdXQ2"
Facturama.Clients.Remove(client_Id, function(result)
{console.log("Eliminado",result); });

```

### Editar Cliente

```javascript

var UpdateClient = 
{
     "Id":"GJ5YJi5rz_-uCcFbfOATDQ2",
    "Rfc": "URE180429TM6",
    "Name": "UNIVERSIDAD ROBOTICA ESPAÑOLA",
    "FiscalRegime": "601",
    "Email": "pruebas@facturama.mx",
    "CfdiUse": "G03",
    "TaxResidence": "65000",
    "NumRegIdTrib": "131494-1055",
    "TaxZipCode": "65000",
    "Address": 
	{
        "Street": "Calle de Pruebas",
        "ExteriorNumber": "123",
        "InteriorNumber": "456",
        "Neighborhood": "COLOMBIA",
        "ZipCode": "65000",
        "Locality": "NUEVO LEON",
        "Municipality": "ANAHUAC",
        "State": "NUEVO LEON",
        "Country": "Mex"
    },
    
};


cliente_id="GJ5YJi5rz_-uCcFbfOATDQ2";
Facturama.Clients.Update(client.Id, UpdateClient, function(result)
{console.log("Edición", result); });

```
### Obtener todos los clientes
```javascript
Facturama.Clients.List(function(result)
{ console.log("todos",result);	});
```

### Obtener Cliente Filtrado por RFC

```javascript
client_Rfc="URE180429TM6";
Facturama.Clients.Get(client.Rfc, function(result)
{console.log("Obtener",result); });

```

### Obtener Ciente Filtrado por ID

```javascript
client_Id="GJ5YJi5rz_-uCcFbfOATDQ2";
Facturama.Clients.Get(client.Id, function(result)
{console.log("Obtener",result); });
```

## Productos
### Agregar Producto

```javascript
var newProduct = {
    "Unit": "Servicio",
    "UnitCode": "E48",
    "IdentificationNumber": "WEB003",
    "Name": "Sitio Web CMS",
    "Description": "Desarrollo e implementación de sitio web empleando un CMS",
    "Price": 6500.0,
    "CodeProdServ": "43232408",
    "CuentaPredial": "123",
    "Taxes": [
    {
        "Name": "IVA",
        "Rate": 0.16,
        "IsRetention": false,
        "IsFederalTax": true
    },
    {
        "Name": "ISR",
        "IsRetention": true,
        "IsFederalTax": true,
        "Total": 0.1
    },
    {
        "Name": "IVA",
        "IsRetention": true,
        "IsFederalTax": true,
        "Total": 0.106667
    }
  ]
};

Facturama.Products.Create(newProduct, function(result)
{console.log("Creación",result); });
```

### Listar Productos

```javascript
Facturama.Products.List(function(result)
{ console.log("Todos",result);});
```

### Obtener Productos por ID

```javascript
product_Id="yogmRnclhMckG5tlFmtAlg2",
Facturama.Products.Get(product_Id, function(result)
{ console.log("Bbtener",result); });
```

### Eliminar Producto

```javascript
product_Id="yogmRnclhMckG5tlFmtAlg2",
Facturama.Products.Remove(product_Id, function(result)
{ console.log("Eliminado",result); });
```

## Lugares de Expedición 
### Crear NUeva Sucursal (Branch Office)

```javascript
```

### LIstar Sucursales

```javascript
```


## CFDI3.3
###Tipo Ingreso
```javascript

```

##CFDI 4.0
### Tipo Ingreso

```javascript
```

### Complemento Pago 2.0

```javascript
```

## Cancelar CFDI

```javascript
Facturama.Cfdi.Cancel(cfdi.Id + "?type=issued", function(result){...}, function(error) {...});
```

## Descargar Factura

```javascript
Facturama.Cfdi.Download("pdf", "issued", cfdi.Id, function(result){...});
Facturama.Cfdi.Download("xml", "issued", cfdi.Id, function(result){...});
```

## Cancelar Retenciones
## Obtener CFDI con keyword
```javascript
var rfc = "XEXX010101000";
Facturama.Cfdi.List("?type=issued&keyword=" + rfc, function(result){...});
```

## Enviar CFDI por email



