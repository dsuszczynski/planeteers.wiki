# Project evaluation plan
Planeteers is a CLI game modeled on _Captain Planet and the Planeteers_ which is an American animated environmentalist television program. See more on [Wikipedia](https://en.wikipedia.org/wiki/Captain_Planet_and_the_Planeteers).

## Ineration 1
**Release: 17.05.2016**
* Implement a basic architecture
* CLI Helper
* Parameterizing console commands
* Utils classes based in Singleton pattern
* Introduce Positive Characters and Negative Characters classes
* Level and mission implemented based in Factory pattern
* Negative Characters accessible via Factory pattern
* Describe first continent (Europe) and its 2 missions
* Implement fight algorithms
* Introduce Gaia as a narrator
* 3 difficulty levels (configurable via property file)
* Main texts and conversations in resource files
* Colorful console output
* Loan and Save game based on Serialization

## Iteration 2
* Implement all missing continents and missions with usage of all Negative Characters
* Introduce map for each level
* Allow Player to make decisions in scenario (not fixed scenario)
* Start game with one Positive Character and gradually meet other
* Random Negative Characters weakness on Positive Characters powers
* Introduce Captain Planet based on Observer pattern

## Iteration 3
* Introduce multilingualism
* Escape from Fight
* Small fights between battles with main enemies (random as a result of exploring map)