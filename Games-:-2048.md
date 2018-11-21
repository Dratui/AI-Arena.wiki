<u> board_2048.py </u> : <i>init_board</i> BOARD board -> BOARD board : initialize a board game with 2 tiles : one 2 and one 4

<u> init_game_2048.py </u> : <i>create_2048.py</i> GAME new_game, INT number_of_players -> Nothing : change the modular new_game object to match the rules and playstyle of the 2048.

<u> player_interaction_2048 </u> : all the function that ask the user via console (`input`) for the parameters.
<ul>
<li> player_setup_theme </li> : Nothing -> STRING theme_number : ask for the 2048 theme in the console (themes listed in themes.py) and return it
<li> player_setup_size </li> : Nothing -> INT size_number : : ask for the 2048 grid size in the console ( 4 is the usual value) and return it.
<li> get_player_size </li> : Nothing -> INT size_number : : ask for the new move to perform in the console (#TODO) and return it.

</ul>
