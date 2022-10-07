# Localidades
API referente aos países e às divisões político-administrativas do Brasil bem como meso e microrregiões.
- [Municípios](#municípios)
- [Ufs](#ufs)
- [Regiões](#regiões)
- [Países](#países)

## Municípios
- [Municípios por UF](#municípios-por-uf)
### Municípios por UF
```php
require 'vendor/autoload.php';

use Pedrazzi\Ibge\Localidades\Municipios;

// instancia a class Municipios
$local = new Municipios();

// 35 código do estado de São Paulo
$local->uf('35');

// ordenar por nome (opcional)
$local->setOrderName();

// nivelar hierarquia na resposta do JSON (opcional)
$local->setNivelado();

// retorna resultado
$result = $local->request();

```

## Ufs

## Regiões

## Países