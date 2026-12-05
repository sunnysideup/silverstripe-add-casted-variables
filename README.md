# Silverstripe Module to add Casted (casting) Variables to the CMS Fields

[![Build Status](https://travis-ci.org/sunnysideup/silverstripe-add-casted-variables.svg?branch=master)](https://travis-ci.org/sunnysideup/silverstripe-add-casted-variables)
[![Scrutinizer Code Quality](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-add-casted-variables/badges/quality-score.png?b=master)](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-add-casted-variables/?branch=master)
[![codecov.io](https://codecov.io/github/sunnysideup/silverstripe-add-casted-variables/coverage.svg?branch=master)](https://codecov.io/github/sunnysideup/silverstripe-add-casted-variables?branch=master)

[![Latest Stable Version](https://poser.pugx.org/sunnysideup/add-casted-variables/version)](https://packagist.org/packages/sunnysideup/add-casted-variables)
[![License](https://poser.pugx.org/sunnysideup/add-casted-variables/license)](https://packagist.org/packages/sunnysideup/add-casted-variables)
[![Monthly Downloads](https://poser.pugx.org/sunnysideup/add-casted-variables/d/monthly)](https://packagist.org/packages/sunnysideup/add-casted-variables)

## TL;DR

Create 

use like this:

```php

class MyDataObject extends DataObject
{

    private static $casting = [
        'SomethingCool' => 'Varchar',
    ]

    public function getCMSFields()
    {
        $fields = parent::getCMSFields();
        Injector::inst()->get(AddCastedVariablesHelper::class)->AddCastingFields(
            $this,
            $fields,
            [
                'MyOtherMethod' => 'Varchar',
            ],
            [
                'LastEdited',
            ]
        );
    }

    public function getSomethingCool(): string
    {
        return 'Do the mamba!';
    }
}

```

## Requirements

See [composer.json](composer.json) for details.

### Suggested modules

See [composer.json](composer.json) for details.

## Installation

```shell
composer require sunnysideup/add-casted-variables
```

### Configuration

In the `_config` folder you will find the `add-casted-variables.yml.example`
file that shows options for the configuration of this module.

We recommend that you:

1. copy these `add-casted-variables.yml.example` files into your
   `app/_config` folder (where available - otherwise search for `private static $` in the module to see what can be configured)
2. remove the .example extension,
3. delete the lines you do not care about, and
4. adjust the configurations that you would like to use.

## Contributing

We welcome any contributions.
See [CONTRIBUTING.md](CONTRIBUTING.md) for more details.

## Paid assistance

You can pay us to create an improved / adapted version of this module for your own projects.
Please contact us if you like to find out more: [www.sunnysideup.co.nz](https://www.sunnysideup.co.nz).
For example, we can write tests for this module.

## Author

Sunny Side Up Ltd.

## Looking for Silverstripe Modules?

To find other modules, please visit [ssmods.com](https://ssmods.com/).
