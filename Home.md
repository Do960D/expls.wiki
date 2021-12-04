//set mode: hum vs. hum, ai vs hum, ai vs ai.
//if one of players is ai set difficult (easy \ hard)
//who move fist
//deploy playfield
//set move in playfied
//check victory conditions
//gameover / next move


#include <iostream>
#include <string>

int winner;


int main()
{
	std::string introduceAI = "or type `AI` to force the machine to take a players place!";

	std::cout << "\t\t\t\ Welcome to the X vs O ! \n";
	std::cout << "\t\t\t\ ======================= \n\n";
	std::cout << "Enter your name, " << introduceAI << "\n";

	std::string player1;
	std::cin >> player1;

	std::cout << "Accepted! Now enter your opponents name " << introduceAI << "\n";

	std::string player2;
	std::cin >> player2;




	return winner;
};

