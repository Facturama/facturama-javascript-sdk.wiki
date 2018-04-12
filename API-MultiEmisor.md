## CFDI 3.3, Operaciones con el API MultiEmisor

Creación de CFDI 3.3
```javascript
var cfdi = {
    "Serie": "R",
    "Currency": "MXN",
    "ExpeditionPlace": "78116",
    "PaymentConditions": "CREDITO A SIETE DIAS",
    "Folio": "100",
    "CfdiType": "I",
    "PaymentForm": "03",
    "PaymentMethod": "PUE",
    "Issuer": {
        "FiscalRegime": "601",
        "Rfc": "ESO1202108R2",
        "Name": "EXPRESION EN SOFTWARE"
    },
    "Receiver": {
        "Rfc": "RSS2202108U5",
        "Name": "RADIAL SOFTWARE SOLUTIONS",
        "CfdiUse": "P01"
    },
    "Items": [
    {
        "ProductCode": "10101504",
        "IdentificationNumber": "EDL",
        "Description": "Estudios de viabilidad",
        "Unit": "NO APLICA",
        "UnitCode": "MTS",
        "UnitPrice": 50.0,
        "Quantity": 2.0,
        "Subtotal": 100.0,
        "Taxes": [
        {
            "Total": 16.0,
            "Name": "IVA",
            "Base": 100.0,
            "Rate": 0.16,
            "IsRetention": false
        }
      ],
        "Total": 116.0
    },
    {
        "ProductCode": "10101504",
        "IdentificationNumber": "001",
        "Description": "SERVICIO DE COLOCACION",
        "Unit": "NO APLICA",
        "UnitCode": "E49",
        "UnitPrice": 100.0,
        "Quantity": 15.0,
        "Subtotal": 1500.0,
        "Discount": 0.0,
        "Taxes": [
        {
            "Total": 240.0,
            "Name": "IVA",
            "Base": 1500.0,
            "Rate": 0.16,
            "IsRetention": false
        }
      ],
        "Total": 1740.0
    }
  ]
};

Facturama.Cfdi.Create(cfdi, function(result){...}, function(error) {...});
```
Cancelación
```javascript
Facturama.Cfdi.Cancel(cfdi.Id, function(result){...}, function(error) {...});
```
Descarga en el formato deseado xml, html ó pdf
```javascript
Facturama.Cfdi.Download("pdf", "issuedLite", cfdi.Id, function(result){...});
Facturama.Cfdi.Download("xml", "issuedLite", cfdi.Id, function(result){...});
```
Consulta tus facturas en cualquier momento mediante algun atributo en específico
```javascript
var rfc = "XAXX010101000";
Facturama.Cfdi.List("?rfc=" + rfc, function(result){...});
```

## Otras Operaciones
* CRUD de Certificados Digitales para diferentes RFC's



