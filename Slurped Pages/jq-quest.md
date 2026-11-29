---
link: https://codeberg.org/gturri/jq-quest
byline: gturri
site: Codeberg.org
excerpt: Ramp-up on "jq" (starting from 0) in a gamified way
tags:
  - jq
  - json
slurped: 2026-11-23T16:10
title: jq-quest
---

Exercises to learn jq hands-on.

To use it:

1. [Install jq](https://jqlang.org/) (the exercices there are tested with jq 1.8)
2. Clone this repo and start a shell at its root
3. Try the exercises using the `jq-quest.sh` script.

For instance for the first one, let's first display the exercise, by running the script with just the name of the exercise file:

```
$ ./jq-quest.sh 1-pretty-print.json

INSTRUCTION: Pretty print the json
INPUT: {"k1": "v1", "k2":[1, 3, 7]}
EXPECTED OUTPUT: {
  "k1": "v1",
  "k2": [
    1,
    3,
    7
  ]
}
```

To pretty print, we should use the . operator. We should make sure we put the solution in quotes, like this:

```
$ ./jq-quest.sh 1-pretty-print.json '.'
SUCCESS
```

Awesome, we succeeded.

IF we need help we should of course have a look at [jq doc](https://jqlang.org/manual/) first. If it's not enough we can have a hint, with the `hint` command:

```
$ ./jq-quest.sh 1-pretty-print.json hint
```

If it's still enough, we can use the `solution` command to get a possible solution:

```
$ ./jq-quest.sh 1-pretty-print.json solution
POSSIBLE SOLUTION: .
```