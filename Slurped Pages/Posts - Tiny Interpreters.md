---
link: https://blog.tinyinterpreters.dev/posts/
byline: Dwayne Crooks
site: Tiny Interpreters
excerpt: Learn how programming languages work, one tiny interpreter at a time.
slurped: 2026-11-24T17:21
title: Posts | Tiny Interpreters
tags:
  - interpreter
  - elm
---

All the articles I've posted.

- [
    
    ## Deriving the Y-combinator
    
    ](https://blog.tinyinterpreters.dev/posts/deriving-the-y-combinator/)
    
    2 Nov, 2026
    
    Derive the Z-combinator from self-application using simple program transformations, then discover its relationship to the Y-combinator.
    
- [
    
    ## Recursion without Recursive Bindings
    
    ](https://blog.tinyinterpreters.dev/posts/recursion-without-recursive-bindings/)
    
    12 Oct, 2026
    
    Learn how to express recursion in FUN even though it lacks recursive bindings.
    
- [
    
    ## FUN: Making Curried Functions Work in the Presence of Free Variables
    
    ](https://blog.tinyinterpreters.dev/posts/fun-currying-free-variables/)
    
    27 Sep, 2026
    
    Fix a subtle problem with currying and free variables by changing what FUN stores in a function value, uncovering closures along the way.
    
- [
    
    ## FUN: First-Class Functions, Currying, and a Surprise
    
    ](https://blog.tinyinterpreters.dev/posts/fun-first-class-functions/)
    
    21 Sep, 2026
    
    Extend LET with first-class functions, then use currying and partial application to uncover an unexpected consequence of how function calls are evaluated.
    
- [
    
    ## LETDEP: Dependency-Ordered Binding Semantics for let Expressions
    
    ](https://blog.tinyinterpreters.dev/posts/letdep/)
    
    11 Sep, 2026
    
    LETDEP gives multiple-binding let expressions dependency-ordered binding semantics: initializer dependencies determine the evaluation order, allowing forward references while rejecting duplicate names and cyclic bindings.
    
- [
    
    ## LETSEQ: Sequential Binding Semantics for let Expressions
    
    ](https://blog.tinyinterpreters.dev/posts/letseq/)
    
    10 Sep, 2026
    
    LETSEQ gives multiple-binding let expressions sequential binding semantics: bindings are evaluated in source order, with each new binding becoming available to the ones that follow it.
    
- [
    
    ## LETPAR: Parallel Binding Semantics for let Expressions
    
    ](https://blog.tinyinterpreters.dev/posts/letpar/)
    
    9 Sep, 2026
    
    LETPAR gives multiple-binding let expressions parallel binding semantics: every initializer is evaluated in the incoming environment, so sibling bindings cannot see one another.
    
- [
    
    ## Multiple-Binding let Expressions - Syntax Before Semantics
    
    ](https://blog.tinyinterpreters.dev/posts/multiple-binding-let-expressions/)
    
    8 Sep, 2026
    
    Extend LET so a single let expression can contain multiple bindings, updating the grammar, AST, and parser before deciding what those bindings mean.
    
- [
    
    ## LET: Introducing Local Bindings and Scope
    
    ](https://blog.tinyinterpreters.dev/posts/let/)
    
    7 Sep, 2026
    
    LET extends VAR with let expressions, allowing programs to introduce local bindings and showing how environments determine their scope and support shadowing.
    
- [
    
    ## VAR: Variables and Environments
    
    ](https://blog.tinyinterpreters.dev/posts/var/)
    
    31 Aug, 2026
    
    VAR extends IF with variable expressions and environments, making evaluation depend on context as variable names are looked up in the current environment.
    
- [
    
    ## IF: Conditional Expressions and Selective Evaluation
    
    ](https://blog.tinyinterpreters.dev/posts/if/)
    
    24 Aug, 2026
    
    IF extends ZERO with conditional expressions, using Boolean conditions to choose which of two branches to evaluate while leaving the other unevaluated.
    
- [
    
    ## Make it a Syntax Error
    
    ](https://blog.tinyinterpreters.dev/posts/make-it-a-syntax-error/)
    
    20 Aug, 2026
    
    See how grammar and AST design in a tiny Elm interpreter can turn runtime type errors into syntax errors, simplify evaluation, and connect to GADTs.
    
- [
    
    ## ZERO: Boolean Values and Runtime Type Errors
    
    ](https://blog.tinyinterpreters.dev/posts/zero/)
    
    17 Aug, 2026
    
    ZERO extends DIFF with the zero? predicate and Boolean values, then introduces runtime type errors for expressions that use values of the wrong type.
    
- [
    
    ## Simplifying Whitespace with Lexeme Parsers in Elm
    
    ](https://blog.tinyinterpreters.dev/posts/lexeme-parsers-in-elm/)
    
    14 Aug, 2026
    
    Learn how lexeme parsers simplify whitespace handling in elm/parser by consuming trailing whitespace and keeping parsers close to the grammar.
    
- [
    
    ## Why Recursive Elm Parsers Need Parser.lazy
    
    ](https://blog.tinyinterpreters.dev/posts/why-recursive-elm-parsers-need-parser-lazy/)
    
    12 Aug, 2026
    
    Learn why recursive Elm parsers create cyclic definitions, how Parser.lazy breaks the cycle, and when recursive parsers do and don't need it.
    
- [
    
    ## DIFF: When Expressions Contain Expressions
    
    ](https://blog.tinyinterpreters.dev/posts/diff/)
    
    10 Aug, 2026
    
    DIFF extends CONST with difference expressions whose operands are themselves expressions, revealing the same recursive structure in the grammar, AST, parser, and evaluator.
    
- [
    
    ## Setting Up a Reproducible Elm Interpreter Project with Nix
    
    ](https://blog.tinyinterpreters.dev/posts/setting-up-a-reproducible-elm-interpreter-project-with-nix/)
    
    6 Aug, 2026
    
    Set up a reproducible Elm interpreter project with a Nix flake, Elm tooling, helper commands, source and test structure, and grammar documentation.
    
- [
    
    ## Testing an Elm Interpreter with elm-test
    
    ](https://blog.tinyinterpreters.dev/posts/testing-an-elm-interpreter-with-elm-test/)
    
    4 Aug, 2026
    
    Learn how to test an Elm interpreter with elm-test at the lexer, parser, and interpreter boundaries, then extract a reusable testValue helper.
    
- [
    
    ## CONST: From Source Text to Value
    
    ](https://blog.tinyinterpreters.dev/posts/const/)
    
    3 Aug, 2026
    
    CONST is a tiny Elm interpreter for non-negative integer constants, showing the path from source text through an AST to an evaluated value.