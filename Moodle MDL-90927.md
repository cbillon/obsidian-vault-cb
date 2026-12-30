---
tags:
  - moodle
  - composer
---
I think we could, and should, deprecate `version.php` in favor of `composer.json` To install and use plugins with composer we will need `composer.json` set, so we either need to deprecate `version.php` or duplicate all that meta data.  
  
The versions don’t really make sense, supporting 405 → 503, but NOT 500 isn’t realistic but just wanted to list every field as an example.

`$plugin->component = 'local_myplugin'; 
$plugin->version = 2025010100; 
$plugin->requires = 2022112800; // Moodle 4.1 
$plugin->supported = [405, 503]; 
$plugin->incompatible = 500; 
$plugin->release = '1.0.0'; 
$plugin->maturity = MATURITY_STABLE; 
$plugin->dependencies = [ 'mod_forum' => ANY_VERSION, ];`

Take this example of a mock plugin. We can do the exact same with `composer.json`  
  

`{ "name": "moodle-plugin/local_myplugin", "description": "Example Moodle local plugin", "type": "moodle-local", "license": "GPL-3.0-or-later", "version": "20250101.0.0", "minimum-stability": "stable", "require": { "moodle/lms": ">= 4.1", "moodle-plugin/mod_forum": "*" }, "conflict": { "moodle/lms": "5.0.*" } "extra": { "installer-name": "myplugin", "moodle": { "version": "1.0.0", "supported": [405, 503], "maturity": "MATURITY_STABLE" } } }`

I’ve used `$plugin->version` for the real version file, and kept `$plugin->release` as the string. The format is what I’ve already been using, YYYYMMDD.XX.YY so just treating the date as the major, XX as the minor and any decimals as the patch.  
  
My goal of this tracker would be to add support to moodle core for using `composer.json` as well as not allowing both `version.php` and `composer.json` I think allowing a plugin to use both is redundent and just opens it up for confusion if the 2 do not match. So it would no longer be a required file, but still works as expected for now.

I could also provide a tool to re-generate `version.php` based on a plugins `composer.json` and do it as a MR to the moodle plugin CI. This would allow anyone to easily re-generate a `version.php` file if they have tooling that relies on it by just running CI on it, rather than needing to update their tooling immediately.