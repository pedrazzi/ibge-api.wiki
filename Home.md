# Documentação API IBGE

Documentação da biblioteca `PHP` para consulta dos dados da API oficial do IBGE.

## Instalação

Execute o seguinte comando para instalar esta biblioteca:

```bash
composer require pedrazzi/ibge-api
```

## Como utilizar

Você deve adicionar o autoload.php do composer no seu arquivo PHP.

```php
require 'vendor/autoload.php';
```

## Serviços
Documentação dos serviços disponíveis.

* [Localidades](https://github.com/pedrazzi/ibge-api/wiki/Localidades)

>NOTA: a API faz apenas buscas por localidades: estados, cidades, regiões e países.
Em breve serão implantadas novas requisições.
