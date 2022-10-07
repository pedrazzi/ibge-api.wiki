# Localidades
API referente aos países e às divisões político-administrativas do Brasil bem como meso e microrregiões.
- [Classe Localidades](#classe-localidades)
- [Municípios](#municípios)
  - [Municípios](#municípios)
  - [Municípios por UF](#municípios-por-uf)
  - [Municípios por mesorregião](#municípios-por-mesorregião)
  - [Municípios por microregião](#municípios-por-microregião)
  - [Municípios por região imediata](#municípios-por-região-imediata)
  - [Municípios por região intermediária](#municípios-por-região-intermediária)
  - [Municípios por região](#municípios-por-região)
- [Ufs](#ufs)
- [Regiões](#regiões)
- [Países](#países)
## Classe Localidades
Essa classe agrupa todas as classes da API de Localidades do IBGE
```php
require 'vendor/autoload.php';

use Pedrazzi\Ibge\Localidades\Localidades;

$local = new Localidades();

/* Instância Ufs */
$ufs = $local::Ufs();

// Busca estado de SP e RJ
$ufs->get('35|33');
$spRj = $ufs->request();

/* Instância Municipios */
$municipios = $local::Municipios();

// municípios de SP
$municipios->uf('35');
$municipiosSp = $municipios->request();

// todos municípios
$municipios->municipios();
$municipiosAll = $municipios->request();

// municípios de Macapá-AP
$municipios->municipios(1600303);
$municipiosId = $municipios->request();

// Outros metódos de pesquisa podem ser encontrados na documentação da classe Municipios()

/* Instância paises */
$regioes = $local::Regioes();

// Busca regiões de Sudeste e Sul
$regioes->get('3|4');
$sudesteSul = $regioes->request();

/* Instância Paises */
$paises = $local::Paises();

// Busca países Argentina e Brasil
$paises->get('32|76');
$argentinaBrasil = $paises->request();
```
## Municípios
- [Municípios](#municípios)
- [Municípios por UF](#municípios-por-uf)
- [Municípios por mesorregião](#municípios-por-mesorregião)
- [Municípios por microregião](#municípios-por-microregião)
- [Municípios por região imediata](#municípios-por-região-imediata)
- [Municípios por região intermediária](#municípios-por-região-intermediária)
- [Municípios por região](#municípios-por-região)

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
### Municípios por mesorregião
Obtém o conjunto de municípios do Brasil a partir dos identificadores das mesorregiões
```php
require 'vendor/autoload.php';

use Pedrazzi\Ibge\Localidades\Municipios;

// instancia a classe Municipios
$local = new Municipios();

// Obtém os dados referentes aos municípios das mesorregiões Noroeste Fluminense/RJ (3301) e Norte Fluminense/RJ (3302)
$local->mesorregioes('3301|3302');

// ordenar por nome (opcional)
// $local->setOrderName();

// nivelar hierarquia na resposta do JSON (opcional)
// $local->setNivelado();

// retorna resultado
$result = $local->request();
```
### Municípios por microrregião
Obtém o conjunto de municípios do Brasil a partir das $id das microrregiões
```php
require 'vendor/autoload.php';

use Pedrazzi\Ibge\Localidades\Municipios;

// instancia a classe Municipios
$local = new Municipios();

// Obtém os dados referentes aos municípios das microrregiões Itaperuna/RJ (33001) e Três Rios/RJ (33005)
$local->microrregioes('33001|33005');

// ordenar por nome (opcional)
// $local->setOrderName();

// nivelar hierarquia na resposta do JSON (opcional)
// $local->setNivelado();

// retorna resultado
$result = $local->request();
```
### Municípios por região imediata
Obtém o conjunto de municípios do Brasil a partir dos identificadores das regiões imediatas
```php
require 'vendor/autoload.php';

use Pedrazzi\Ibge\Localidades\Municipios;

// instancia a classe Municipios
$local = new Municipios();

// Obtém os dados referentes aos municípios das regiões imediatas Colatina/ES (320005) e Cachoeiro de Itapemirim/ES (320007)
$local->regioesImediatas('320005|320007');

// ordenar por nome (opcional)
// $local->setOrderName();

// nivelar hierarquia na resposta do JSON (opcional)
// $local->setNivelado();

// retorna resultado
$result = $local->request();
```
### Municípios por região intermediária
Obtém o conjunto de municípios do Brasil a partir dos identificadores das regiões intermediárias
```php
require 'vendor/autoload.php';

use Pedrazzi\Ibge\Localidades\Municipios;

// instancia a classe Municipios
$local = new Municipios();

// Obtém os dados referentes aos municípios das regiões intermediárias Luziânia - Águas Lindas de Goiás/GO (5206) e Rondonópolis/MT (5105)
$local->regioesIntermediarias('5206|5105');

// ordenar por nome (opcional)
// $local->setOrderName();

// nivelar hierarquia na resposta do JSON (opcional)
// $local->setNivelado();

// retorna resultado
$result = $local->request();
```
### Municípios por região
Obtém o conjunto de municípios do Brasil a partir dos identificadores das regiões
```php
require 'vendor/autoload.php';

use Pedrazzi\Ibge\Localidades\Municipios;

// instancia a classe Municipios
$local = new Municipios();

// Obtém os dados referentes aos municípios das regiões Sudeste (3) e Sul (4)
$local->regioes('3|4');

// ordenar por nome (opcional)
// $local->setOrderName();

// nivelar hierarquia na resposta do JSON (opcional)
// $local->setNivelado();

// retorna resultado
$result = $local->request();
```
## Ufs
Obtém o conjunto de Unidades da Federação do Brasil a partir dos respectivos identificadores
```php
require 'vendor/autoload.php';

use Pedrazzi\Ibge\Localidades\Ufs;

// instancia a classe Ufs
$local = new Ufs();

// Obtém os dados referentes ao Rio de Janeiro (33) e São Paulo (35)
$local->get('33|35');

// ordenar por nome (opcional)
// $local->setOrderName();

// nivelar hierarquia na resposta do JSON (opcional)
// $local->setNivelado();

// retorna resultado
$result = $local->request();
```
## Regiões
Obtém o conjunto de regiões a partir dos respectivos identificadores
```php
require 'vendor/autoload.php';

use Pedrazzi\Ibge\Localidades\Regioes;

// instancia a classe Regioes
$local = new Regioes();

// Obtéms os dados referentes às regiões Sudeste (3)e Sul (4)
$local->get('3|4');

// ordenar por nome (opcional)
// $local->setOrderName();

// nivelar hierarquia na resposta do JSON (opcional)
// $local->setNivelado();

// retorna resultado
$result = $local->request();
```
## Países
Obtém o conjunto de países a partir dos respectivos identificadores
```php
require 'vendor/autoload.php';

use Pedrazzi\Ibge\Localidades\Paises;

// instancia a classe Paises
$local = new Paises();

// Obtéms os dados referentes aos países Argentina (32) e Brasil (76)
$local->get('32|76');

// ordenar por nome (opcional)
// $local->setOrderName();

// nivelar hierarquia na resposta do JSON (opcional)
// $local->setNivelado();

// retorna resultado
$result = $local->request();
```
