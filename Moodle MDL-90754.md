---
tags:
  - moodle
  - composer
---
Moodles main composer.json file locks all paackages to an exact version e.g. [moodle/composer.json at 90621c9bcaff18bfefecb132ca19b845e350c983 · moodle/moodle](https://github.com/moodle/moodle/blob/90621c9bcaff18bfefecb132ca19b845e350c983/composer.json#L88)  
  
This locks the aws package to this exact security release. We get warnings that there are active security advisories against this.  
  
I think Moodle should lock major and minor versions and let patches un-locked, so minor security issues like this can be fixed with composer update