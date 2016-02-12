UI Steps in the game:

# Login

1. User can enter username, password and a game name.
  - If a user does not exist, a new user is created with these credentials.
2. If the credentials are correct the user will join the game under following conditions:
  - a) Game does not exist, a new game is created
  - b) Game exists, but is not started -> Lobby
  - c) Game exists and is started -> Game

# Lobby

The lobby allows users to create a new game instance. The first user joining the lobby is the leader for this game and has the ability to change preferences and start the game.

# Game

The game's flow is as follows:

## Preparation

In this phase, the game will be prepared.

### Conquering

1. User can conquer countries, that are not already conquered.
2. Only one country at each time can be conquered
3. If all countries are conquered, users can reinforce countries

### Reinforcing

1. If it is the user's turn, a double click on a country reinforces the country.
2. Step 1 is repeated, until all users' armys are placed
3. The game will started.

## Started