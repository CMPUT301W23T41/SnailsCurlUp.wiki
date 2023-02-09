# Product Backlog

This page includes tables documenting the "story points" and "risk level" of each user story, as decided on by the group. These values are subject to change at any point in the future as more information is uncovered about each task and its implementation.

Our scoring system for the story points works as follows: each user story is classified into one of five categories describing the size and complexity of the problem. Each size also has a numeric value associated with it, which can be thought of as the "weight" of the task. The goal is to try and approximate the workload numerically so that we can distribute tasks based on weight to the different team members and have a quantifiable way to help redistribute work to ensure every team member is contributing equally. The numeric values of the story points are loosely based off of the Fibonacci sequence in an attempt to more naturally describe the relative weight of tasks.

The five different sizes we use are:

| Symbol | Name        | Story Points   |
|--------|-------------|----------------|
| XS     | Extra Small | 1 Story Point  |
| S      | Small       | 2 Story Points |
| M      | Medium      | 3 Story Points |
| L      | Large       | 5 Story Points |
| XL     | Extra Large | 8 Story Points |

We also categorize user stories by risk as well. This is an indication of how likely it is that a feature can be implemented, and is based off of how many new concepts are introduced to the codebase, whether or not third-parties are involved (third-party libraries, third-party computer systems), etc. Risk is measured by the following system:

| Symbol | Name        | Meaning                                                                                                   |
|--------|-------------|-----------------------------------------------------------------------------------------------------------|
| LOW    | Low Risk    | Task poses no serious risk to project. Uses familiar concepts and doesn't introduce anything novel.       |
| MID    | Medium Risk | Task poses a moderate risk to project. May involve a third-party library or novel technology.             |
| HIGH   | High Risk   | Task poses a serious risk to project. Introduces many new concepts that introduce lots of room for error. |

-----

# User Stories
The following is a list of partial user stories given to us in the project requirements. The story points and risk assessments are included with each story.

## Player
| Story ID    | Description                                            | Story Points  | Risk Level |
|-------------|--------------------------------------------------------|---------------|------------|
| US 01.01.01 | As a player, I want to add new QR codes to my account. | XS (1 Point)  | LOW        |
| US 01.02.01 | As a player, I want to see what QR codes I have added to my account. | XS (1 Point) | LOW |
| US 01.03.01 | As a player, I want to remove QR codes from my account. | XS (1 Point) | LOW |
| US 01.04.01 | As a player, I want to see my highest and lowest scoring QR codes. | S (2 Points) | LOW |
| US 01.05.01 | As a player, I want to see the sum of scores of QR codes that I have scanned. | XS (1 Point) | LOW |
| US 01.06.01 | As a player, I want to see the total number of QR codes that I have scanned. | XS (1 Point) | LOW |
| US 01.07.01 | As a player, I want to see other player’s profiles | XL (8 Points) | MID |

## Game QR Codes
| Story ID | Description | Story Points | Risk Level |
|----------|-------------|--------------|------------|
| US 02.01.01 | As a player, I want to be able to scan QR codes and record a photo of the location or object, and the geolocation of the location or object. | M (3 Points) | MED |
| US 02.02.01 | As a player, I want to be able to comment on QR codes. | XS (1 Point) | LOW |
| US 02.03.01 | As a player, I want to be able to browse QR codes that other players have scanned. | L (5 Points) | MID |
| US 02.04.01 | As a player, I want to see that other players have scanned the same QR code. | M (3 Points) | LOW |
| *US 02.05.01* | *As a player, I want QR codes to have a unique human readable name.* | M (3 Points) | LOW |
| *US 02.06.01* | *As a player, I want to see a visual representation of a QR code relatively unique to that QR code.* | M (3 Points) | LOW |

## Player Profile
| Story ID | Description | Story Points | Risk Level |
|----------|-------------|--------------|------------|
| US 04.01.01 | As a player, I want a profile with a unique username and my contact information. | S (2 Points) | LOW |
| US 04.02.01 | As a player, I do not want to log into my application using a username and password as my device can identify me. | L (5 Points) | MID |

## Searching
| Story ID | Description | Story Points | Risk Level |
|----------|-------------|--------------|------------|
| US 05.01.01 | As a player, I want to search for other players by username. | S (2 Points) | MID |
| US 05.02.01 | As a player, I want to search for nearby QR codes by using geolocation. | L (5 Points) | HIGH |

## Location
| Story ID | Description | Story Points | Risk Level |
|----------|-------------|--------------|------------|
| US 06.01.01 | As a player, I want to see a map of geo-locations of nearby QR codes. | L (5 Points) | MID |

## Scoring
| Story ID | Description | Story Points | Risk Level |
|----------|-------------|--------------|------------|
| US 07.01.01 | As a player, I want to see game-wide high scores of all players. | L (5 Points) | MID |
| US 07.02.01 | As a player, I want an estimate of my ranking for the highest scoring unique QR code. | L (5 Points) | MID |

## Privacy
| Story ID | Description | Story Points | Risk Level |
|----------|-------------|--------------|------------|
| US 08.01.01 | As a player, I don’t want the actual code recorded. E.g., so I can scan and score my vaccine passport. | S (2 Points) | LOW |
| US 08.02.01 | As a player, I want to be able to decline recording geolocation for privacy reasons. | S (2 Points) | LOW |

## Owner
| Story ID | Description | Story Points | Risk Level |
|----------|-------------|--------------|------------|
| US 09.01.01 | As an owner, I don’t want to store big images online. | M (3 Points) | LOW |