All users rates game. A user doesn't wants to play games that has a rating of 0-2. A unrated game is rated based on average rating for similar games (same category). If a game has many categories the avarage is calculated from all categories.

1. Get all games that the participants owen
1. Get the participants rating for the games
1. Remove games with rating lower that or equal to 2
1. Calculate avarage rating for all games
1. Return an array with rows order from higest rating to lowest. The all_players_have_rated is s boolean that indicates if all playsers have rated the game. {[game_name, rating, all_players_have_rated]}