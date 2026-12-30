---
tags:
  - moodle
  - composer
---
## What are we looking at and why?

To make the installation, maintenance, support, and upgrade of Moodle easier, we’re looking at adding the ability to install Moodle using Composer.

Other large FOSS projects have successfully made this kind of migration, most notably Drupal.

In our case we want to make it possible to install a range of things using Composer, including:

- Moodle;
    
- Moodle plugins; and
    
- Moodle dependencies.
    

We also need to investigate how this impacts:

- Development of core;
    
- Development of plugins; and
    
- Testing.
    

## Main areas of work

The main areas that have been identified for this body of work are:

- the creation of a template project.
    
- a new composer plugin to help install Moodle packages into the correct location.
    
- some ‘scaffolding' tooling to make it easier to install Moodle
    

### Template project

This has been initially called `moodle/seed` (to grow a new site from). This is essentially a GitHub repository whose zip is fetched, unpacked, and then a first `composer install` run.

The main features are:

- a `composer.json` file
    
- a `README.md`
    
- an initial `.gitignore`
    

A new repository has been created (temporarily) at [GitHub - moodle/seed: The seed to grow a Moodle site from](https://github.com/andrewnicols/seed)

When we’re happy with this approach it will be transferred to the moodle organisation, and created in Packagist.

### Composer Installer plugin

This is currently supported using the `composer/installer` package but is not in our control and we have no control as to when any pull requests may (or may not) land. Therefore I feel that we need our own plugin which we can manage.

A new plugin has therefore been created to support this:

- GitHub Repository: [GitHub - moodle/composer-installer](https://github.com/moodle/composer-installer)
    
- Packagist entry: [moodle/composer-installer - Packagist.org](https://packagist.org/packages/moodle/composer-installer)
    

### Scaffolding

Because the `moodle` directory is removed and replaced at every composer `install` or `upgrade` operation we cannot put files like `config.php` into the Moodle root. Therefore we need to put it into the Composer package root.

The scaffold tooling creates a ‘shim' in the `moodle` directory so that Moodle continues to operate as normal.

Similar shims are also create for the`vendor/autoload.php` so that it can be correctly loaded from the correct location.

A new repository has been created (temporarily) at [GitHub - moodle/moodle-composer-scaffold](https://github.com/andrewnicols/moodle-composer-scaffold)

When we’re happy with this approach it will be transferred to the moodle organisation, and created in Packagist.

## Changes to Moodle

Most of the changes required for this project actually exist _outside_ of Moodle. The main Moodle-specific changes are:

- correcting metadata in Moodle’s `composer.json` file;
    
- adding a new `provide` item to the `composer.json` schema; and
    
- supporting a shimmed copy of the `vendor/autoload.php` directory.
    

## Plugin installation

For plugins to support their own installation they must create a `composer.json` file which:

- declares their correctly-formatted name
    
- sets a package `type` of `moodle-[plugintype]` - for example `moodle-block`
    
- declares a dependency on `moodle/composer-installer`
    

Ideally plugins should also:

- declare a depenency on `moodle/lms`, which is the Composer Virtual Package which is provied by `moodle/moodle` and would be provided by `moodle/workplace` in the future.
    

## Backwards compatibility

This change is intended to be **optional** in the first instance.

A current Moodle install will be able to continue as normal, but will not be able to install plugins using Composer.

Any third-party dependencies of Moodle (for example Guzzle, Slim, PSRs, AWS-SDK) should be installable in both the current system, _and_ a Composer-based installation (obviously not at the same time).