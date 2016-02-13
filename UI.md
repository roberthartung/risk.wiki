The UI provides the following views and steps:

# Login

The first page that shows up is a login form with username, password and a game name. Following steps can be taken here:

1. The user enters the information.
  - If a user does not exist, a new user is created with these credentials on-the-fly.
2. If the credentials are correct the user will join the game under following conditions:
  - a) Game does not exist, a new game is created
  - b) Game exists, but is not started -> Join Lobby
  - c) Game exists and is started -> Join Game

# Lobby

The first user joining the lobby is the leader for this game and has the ability to change preferences and start the game.

# Game

The game's flow is as follows:

## Preparation

In this phase, the game will be prepared.

### Conquering

1. User can conquer countries, that are not already conquered
   - Conquering is done if the user clicks on a country.
   - Only one country at each time can be conquered.
2. If all countries are conquered, users can reinforce countries

### Reinforcing

1. If it is the user's turn, a click on a country reinforces the country.
2. The next user is then able to reinforce.
3. Steps 1./2. are repeated, until all users' armys are placed
   - Afterwards the game starts

## Started

In each round, a user will go through a few steps. A bar at the bottom will show if it's the user's turn.

### Reinforcing

The first step is to reinforce existing countries. At the beginning of this step, the user receives a troop of a specific size, but at least 3.

1. If the user has more than 5 cards, the user has to exchange cards for troops. In all other cases, he CAN exchange cards for troops.
2. The user places his troops until no more available troops are available.

### Attack

1. The user chooses a country to attack.
2. Afterwards he chooses one of his countries to attack from.
3. The attacker starts rolling the dices
4. The defender starts rolling the dices
5. If both the attacker and defender have rolled, the result is shown

### ...

At the end of the turn, a card is drawn, if the user conquered a country.