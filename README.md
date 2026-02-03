#include <iostream>
#include <cstdlib>
#include <ctime>

int main() {
    srand(time(0)); // seed for random number
    int secretNumber = rand() % 100 + 1; // random number between 1-100
    // int secretNumber = 42; // hardcode a number for testing

    int guess;
    std::cout << "Welcome to the Number Guessing Game!\n";
    std::cout << "I've picked a secret number between 1 and 100. Try to guess it.\n";

    while (true) {
        std::cout << "Enter your guess: ";
        std::cin >> guess;

        if (guess < secretNumber) {
            std::cout << "Too Low!\n";
        } else if (guess > secretNumber) {
            std::cout << "Too High!\n";
        } else {
            std::cout << "Congratulations! You guessed the secret number.\n";
            break;
        }
    }

    return 0;
}
