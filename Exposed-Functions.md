The package's default exports are listed below, as well as how to use them.

## Evaluate
`evaluate(expression: string): number`

Takes in a Standard Dice Notation expression and returns the result of the roll as a number

## Forge
`forge(expression: string): Die[]`

Takes in a Standard Dice Notation expression and returns a set of dice with their individual results

## RollMin
`rollMin(dice: Die[]): number`

Takes in a set of dice and returns the lowest possible roll they can produce

## RollMax
`rollMax(dice: Die[]): number`

Takes in a set of dice and returns the highest possible roll they can produce