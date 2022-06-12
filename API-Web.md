# Operaciones generales del CFDI
## Clientes 

```javascript
```
### Crear Nuevo Cliente

```javascript
```

### Eliminar Cliente

```javascript
```

### Editar Cliente

```javascript
```

### Obtener Cliente Filtrado por RFC

```javascript
```

### Obtener Ciente Filtrado por ID

```javascript
```

## Productos
### Agregar Producto

```javascript
```

### Listar Productos

```javascript
```

### Obtener Productos por ID

```javascript
```

### Eliminar Producto

```javascript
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



