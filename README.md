# Unit 3 - Data for Social Good Project

## Introduction

Software engineers develop programs to work with data and provide information to a user. Each user has different needs based on the information they are looking for from data. Your goal is to create a data analysis program for your user that stores and analyzes data to provide the information they need.

## Requirements

Use your knowledge of object-oriented programming, one-dimensional (1D) arrays, and algorithms to create your data analysis program:
- **Write a class** – Write a class to represent your user or business and store and analyze their data with no-argument and parameterized constructors.
- **Create at least two 1D arrays** – Create at least two 1D arrays to store the data that your user needs information about.
- **Write a method** – Write a method that finds or manipulates the elements in a 1D array to provide the information your user needs.
- **Implement a toString() method** – Write a toString() method that returns general information about the data (for example, number of values in the dataset).
- **Document your code** – Use comments to explain the purpose of the methods and code segments and note any preconditions and postconditions.

## User Story 

As a baseball enthusiast, I want to analyze baseball statistics, so I can find the best players.

Who hit the most home runs in the 2025 MLB regular season?

Who had the highest batting average in the 2025 MLB regular season?

Who are the players on the Los Angeles Dodgers?

## Dataset 

MLB 2025 Regular Season Player Statistics

Dataset: https://docs.google.com/spreadsheets/d/1Vnw5WmHkBmqa2D22sBrKDE1thCPwGYSKKMh57jrbURk/edit?usp=sharing

- **Player** (String) - name of player 
- **Position** (String) - position of the player 
- **Team** (String) - the player's team 
- **Batting Average** (double) - the player's batting average 
- **Home Runs** (int) - the number of the player's home runs 

## UML Diagram 

![UML Diagram for my project](U3UMLdiagram.png) 

## Description 

In our Data for Social Good Project, we chose to help a baseball enthusiast analyze different hitter statistics from the 2025 MLB regular season. The dataset we chose was from the MLB official statistics website, and it gave us the names, positions, teams, batting averages, and number of home runs of each player. This information was relevant because we then used it in our code to find the names of the players who had the highest batting average and most home runs. Besides the tester class, we had two classes in our program: a Player class and a UserStory class. The Player class stored the attributes of the player (name, team, position, etc) in a single player object. The UserStory class created Player objects and put them into a 1D array. Additionally, it stored the values from the dataset in the objects by traversing through both the indexes of the array and the files to assign the correct values. Overall, our project addressed the user's goals, as the user could find the best players based on their batting average or home runs.