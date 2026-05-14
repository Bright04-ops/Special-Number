#Guess the Number
🎯 Objective
The goal of this project is to create a dynamic, interactive Number Guessing Game using Java. The application challenges the user to guess a randomly generated number within a specified range, providing real-time feedback and tracking performance through a scoring system.

🎮 Game Features
Random Number Generation: The system selects a random number between 1 and 100.

Interactive Feedback: Tells the user if their guess is "Too High" or "Too Low."

Limited Attempts: To increase difficulty, the user has a fixed number of attempts to find the correct number.

Multiple Rounds: Users can play several rounds to improve their total score.

Score Calculation: Points are awarded based on the speed of the guess and the number of attempts remaining.

🛠️ Tools & Technologies Used
Language: Java (JDK 8 or higher)

API: java.util.Scanner for user input and java.util.Random for number generation.

IDE: Visual Studio Code / IntelliJ IDEA

Version Control: Git & GitHub

🚀 Steps Performed
Logic Development: Implemented the core loop that handles user inputs and compares them with the generated secret number.

User Interface: Designed a clean console-based interaction flow using Scanner to prompt the user for guesses.

Constraint Implementation: Added logic to decrement the "Attempts Left" counter and handle the "Game Over" state when attempts reach zero.

Score Management: Created a scoring algorithm that gives higher points for fewer attempts used.

Multi-round Logic: Wrapped the game in a loop that asks the player if they want to play again, resetting the secret number for each new round.

📊 Outcome
This project demonstrates proficiency in:

Control Structures: Efficient use of while and do-while loops.

Conditional Logic: Managing multiple game states with if-else blocks.

User Input Validation: Ensuring the game handles various numerical inputs smoothly.
