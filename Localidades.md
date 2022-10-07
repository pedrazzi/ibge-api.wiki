# Localidades
API referente aos países e às divisões político-administrativas do Brasil bem como meso e microrregiões.
- [Municípios](#municípios)
  - [Municípios](#municípios)
  - [Municípios por UF](#municípios-por-uf)
- [Ufs](#ufs)
- [Regiões](#regiões)
- [Países](#países)

## Municípios
- [Municípios](#municípios)
- [Municípios por UF](#municípios-por-uf)

### Municípios
Obtém o conjunto de municípios do Brasil a partir dos respectivos identificadores
```php
require 'vendor/autoload.php';

use Pedrazzi\Ibge\Localidades\Municipios;

// instancia a classe Municipios
$local = new Municipios();

// Obtém os dados referentes ao município de Macapá/AP (1600303) e Cachoeiro de Itapemirim/ES (3201209)
// Vazio obtém lista com todos municípios brasileiros
$local->municipios('1600303|3201209');

// ordenar por nome (opcional)
// $local->setOrderName();

// nivelar hierarquia na resposta do JSON (opcional)
// $local->setNivelado();

// retorna resultado
$result = $local->request();
```
### Municípios por UF
Obtém o conjunto de municípios do Brasil a partir dos identificadores das Unidades da Federação
```php
require 'vendor/autoload.php';

use Pedrazzi\Ibge\Localidades\Municipios;

// instancia a classe Municipios
$local = new Municipios();

// 35 código do estado de São Paulo
$local->uf('35');

// ordenar por nome (opcional)
// $local->setOrderName();

// nivelar hierarquia na resposta do JSON (opcional)
// $local->setNivelado();

// retorna resultado
$result = $local->request();
```
## Ufs

## Regiões

## Países