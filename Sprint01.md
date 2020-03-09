

# Sprint 1

## Summary data

**Team Number** - 14

**Sprint Technical Leads** - Ben

**Sprint Start Date** - 03/02/2020

**Sprint End Date** - 17/02/2020


## User stories / task cards

### User stories

- For each turn, the player rolls the two dice. They move the number of spaces shown on the dice and arrive at a board space.Players move clockwise around the board.

- The game is for 2-6 players. Each player is assigned one of the game tokens. The tokens are: boot, smartphone, goblet, hatstand, cat and spoon. Each player takes a turn by rolling two dice to determine how they move around the board. At the outset, all players start on the board space labelled Go and move clockwise around the board.

- At the outset of the game, each player has £1,500 in cash.One player is designated the banker and is responsible for distributing the correct amount of cash to each player. The bank has a total of £50,000 cash. Players may not borrow additional money from the bank, but they can trade game items with the bank.

- At the outset of the game, the two packs of cards labelled “pot luck” or “opportunity knocks” are shuffled and placed on the board. When cards are taken, they must be replaced at the bottom of the corresponding pile.

- You will need a means of initialising it with data on the board layout, the “pot luck” and “opportunity knocks” cards and the details about the various properties (the data that is currently on the cards in the physical version of the game. This data will be provided to you in the form of a set of one or more Excel spreadsheets.As this data will be loaded on start-up from external files, this means that the game is easily customised and Watson Games see this as avaluable selling point of the new electronic version.

### Task cards

- Generate a board dynamically based on a configuration file.

- Six player tokens are generated and placed at Go on the board.

- Each player takes turns to roll two dice.

### Requirements Analysis

#### Functional Requirements

- 

#### Non-functional Requirements

- 

#### Domain Requirements

- 

## Design

### Class Diagram

![PropertyTycoon Class Diagram](https://user-images.githubusercontent.com/20372099/76216671-ed606780-6208-11ea-8cff-bd1087014719.jpg)


## Test plan

### Unit Tests

### Evidence

## Summary

With this sprint we now have a dynamically generated game board from a configuration file which was built from the excel spreadsheets provided by the client. A pair of dice appear on screen and are rolled when the user clicks anywhere on the screen. The player token then moves around the board accordingly.