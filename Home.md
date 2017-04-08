# PHPMentorsWorkflowerBundle

A Symfony bundle for [Workflower](https://github.com/phpmentors-jp/workflower)

[![Total Downloads](https://poser.pugx.org/phpmentors/workflower-bundle/downloads)](https://packagist.org/packages/phpmentors/workflower-bundle)
[![Latest Stable Version](https://poser.pugx.org/phpmentors/workflower-bundle/v/stable)](https://packagist.org/packages/phpmentors/workflower-bundle)
[![Latest Unstable Version](https://poser.pugx.org/phpmentors/workflower-bundle/v/unstable)](https://packagist.org/packages/phpmentors/workflower-bundle)

## Features

* Integration with the service container by the `phpmentors_workflower.process_aware` tag
* Integration with the security system for workflow participants
* Transparent serialization/deserialization support for entities with Doctrine ORM
* Multiple workflow contexts (which are directories where BPMN files are stored)

## Requirements

* PHP `5.3.9` or greater
* [Workflower](https://github.com/phpmentors-jp/workflower/wiki) `1.2.0` or greater
* [Symfony Config component](http://symfony.com/doc/current/components/config/index.html) `2.8.0` or greater
* [Symfony DependencyInjection component](http://symfony.com/doc/current/components/dependency_injection/index.html) `2.8.0` or greater
* [Symfony Finder component](https://symfony.com/doc/current/components/finder.html) `2.8.0` or greater
* [Symfony HttpKernel component](http://symfony.com/doc/current/components/http_kernel/index.html) `2.8.0` or greater
* [Symfony Security component](http://symfony.com/doc/current/components/security/index.html) `2.8.0` or greater
* [Symfony Security bundle](http://symfony.com/doc/current/security.html) `2.8.0` or greater
* (optional) [Doctrine ORM](http://www.doctrine-project.org/projects/orm.html) `2.4.0` or greater
* (optional) [Symfony Doctrine Bridge](https://github.com/symfony/DoctrineBridge) `2.8.0` or greater

## Installation

`PHPMentorsWorkflowerBundle` can be installed using [Composer](http://getcomposer.org/).

First, add the dependency to `phpmentors/workflower-bundle` into your `composer.json` file as the following:

**Stable version:**

```
composer require phpmentors/workflower-bundle "1.3.*"
```

**Development version:**

```
composer require phpmentors/workflower-bundle "~1.4@dev"
```

Second, add `PHPMentorsWorkflowerBundle` into your bundles to register in `AppKernel::registerBundles()` as the following:

```php
// ...
class AppKernel extends Kernel
{
    public function registerBundles()
    {
        $bundles = array(
            // ...
            new PHPMentors\WorkflowerBundle\PHPMentorsWorkflowerBundle(),
        );
        // ...
```

## Configuration

`app/config/config.yml:`

```yaml
# ...

phpmentors_workflower:
    serializer_service: phpmentors_workflower.base64_php_workflow_serializer # Defaults to `phpmentors_workflower.php_workflow_serializer`
    workflow_contexts:
        app:
            definition_dir: "%kernel.root_dir%/../src/AppBundle/Resources/config/workflower" # A directory where BPMN files for the `app` context are stored
```

## Documentation

* [Quick Start Guide](https://github.com/phpmentors-jp/workflower/blob/master/docs/quick-start-guide.md)
* [Release Notes](https://github.com/phpmentors-jp/workflower-bundle/releases)

## Source

### Browse Source Code

[Browse Source Code](https://github.com/phpmentors-jp/workflower-bundle)

### Git Access

```console
git clone https://github.com/phpmentors-jp/workflower-bundle.git
```

## Support

If you find a bug or have a question, or want to request a feature, create an issue or pull request for it on [Issues](https://github.com/phpmentors-jp/workflower-bundle/issues).

## Copyright

Copyright (c) 2015-2017 KUBO Atsuhiro, All rights reserved.

## License

[The BSD 2-Clause License](http://opensource.org/licenses/BSD-2-Clause)
