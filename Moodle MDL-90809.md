---
tags:
  - moodle
  - composer
---
  
I think if were moving towards managing third party libraries via composer, even Moodle itself can be installed by composer now, we should enforce composer commands being available on the server.  
  
This would allow all the internal upgrade commands/management to be able to take advantage of composer. It could make updates as simple as running `composer update moodle/auth_saml2` to update a plugin, shifting any GUI based updates onto composer itself.  
  
It would also allow 3rd party packages to get updated indipendently of core. (see [MDL-90754: Relax composer.json version requirementsOpen](https://moodle.atlassian.net/browse/MDL-90754) ) So if there was a security update to `aws/aws-sdk-php` users could update their dependency without requiring a HQ release