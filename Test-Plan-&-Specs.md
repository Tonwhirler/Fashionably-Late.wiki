# Product Overview
Fashionably Late is a 4-player party game wherein everyone's goal is to arrive in second place. The game art will be in low-poly 3D, with movement and player position based on a game board. Players can pickup abilities along the way to boost, stall or cause other effects on themselves or any other player.

We want to achieve a balance of skill, luck, and sabotage. Players should feel that skill is useful, but not a guaranteed victory. New players should have opportunities to win. Players should also be able to focus on sabotaging others, but not to the degree where real life fights might break out.

# Testing Objective and Specifications
The objective of our test plan is to create a strategy for creating a quality product that matches our requirements and design documents. Our testing will cover the three main sections of our MVP:
* Network Connectivity
* Game Flow
* Pickups (abilities that players pick up as the game progresses)

_The following illustrates a high-level view of tests that need to be performed. This is not an exhaustive list of all testing scenarios and will be updated during game development_.

## Network Connectivity
Tests around network connectivity will test the ability for games to be hosted by a player and connected to by the other players joining the game. 
Tests include:
* Initial connection
* Intended behavior upon timing out during a connection
* intended behavior upon a failed connection
* Correct behavior upon disconnecting/reconnecting


## Game Flow
These tests will test the normal game flow to ensure correct logic and flow according to the design specifications. 
Tests include:
* Correct Menu/Lobby behavior
  * Player selection
  * Game connection (see section above)
  * Game start behavior
    * Game only starts when correct number of players have joined
* Game Play
  * Correct turn order
  * Correct management of pick-ups (see next section)
  * Players move the correct amount of spaces (based on dice roll)
  * Players move in the correct direction
  * Players are unable to perform any actions when it is not their turn
* Game completion
  * Correct winner of the game (the player coming in 2nd place)
  * Game ends and displays results

## Pickups
There are 4 types of abilities that will need to be tested for correctness. These abilities are: Boost(puts a player ahead by a number of spaces); Stall (freezes a player in place for a time); Reverse (makes a player's move backwards for a time); Swap (changes two player's position)
The following tests need to be performed for each ability:
* Correctly show when a player has received an ability
* Correctly show that a player no longer has the ability after using it
* When used, the ability does what is intended
* After the ability is used, normal behavior resumes

# Testing Strategy & Methods
Testing on the system will be performed through manual testing, unit testing as well as other automated testing. Integrating a unit testing tool (NUnit) will be a key indicator of code quality. QA will manage automated testing efforts while all on the team will help with manual testing.

Other essential testing methods for code quality will include: User acceptance testing to verify game play vs game specifications; regression testing to ensure nothing breaks as new features are implemented; and integration tests to verify that different parts of the system jive together well.

## Bug Reporting
Any defects that are found during the testing process are to be reported through the GitHub reporting tool in the following format:
* Title of defect
* Description of problem
* Level of severity
  * Critical - System failure because of loss or corruption of data. No alternatives but to fix the bug.
  * High - Feature failure. Alternatives are difficult.
  * Medium - Feature failure. Alternatives are reasonable.
  * Low - Spelling errors, displays, documentations. Alternatives are easy.
* Steps to reproduce error (if applicable)
* Assignee - developer assigned to fix the defect

_Defects that are reported will be reviewed by the QA manager and assigned to the appropriate developer by the product manager_.