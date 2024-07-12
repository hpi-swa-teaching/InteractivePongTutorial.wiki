In this repository, we employ the following coding guidelines and would encourage all contributors to follow them:

## General

One statement per line, the statement may be multi-line.

Name parameters in squeak-style: `aParameter`, `anInteger`, etc.

One space before an opening bracket and after a closing bracket: `collection do: [:a :b | a + b]`

Space around `@`: `(69 @ 420)`

Space after return character `^`

## Blocks

General form:
`collection do: [:i | | temp var |`

`...`

`].`

Blocks containing only one statement may be truncated to a single line.

## Cascades

One message per line:

`foo new`

`  withMessage: aMessage;`

`  withColor: aColor;`

`  yourself.`

## Messages

Messages are always ended with a period.

One message per line, if there are multiple arguments, the message may be expanded to multiple lines.

## Conditions

`ifTrue`/`ifFalse` moves to next line and is indented:

`(condition)`

`  ifTrue: [foo]`

`  ifFalse: [bar]`