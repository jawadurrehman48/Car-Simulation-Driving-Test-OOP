# Car Simulation Driving Test

A console driving quiz in C++ that tests your knowledge of cars, road scenarios and weather conditions. Built to practice object-oriented programming.

![Test menu](A.png)

## Features

- 15 questions about cars, road scenarios and driving in bad weather
- Three levels: Beginner, Intermediate and Advanced
- Questions appear in random order
- Password prompt before the test starts

## Object-oriented concepts

| Concept | Where it is used |
|---|---|
| Abstraction | `Question` base class |
| Inheritance | `CarQuestion`, `RoadScenarioQuestion` and `WeatherScenarioQuestion` |
| Polymorphism | Each question type has its own `ask()` and `checkAnswer()` |
| Encapsulation | `GameManager` handles the questions and the score |

## Run it

You need a C++ compiler such as g++.

```bash
git clone https://github.com/jawadurrehman48/Car-Simulation-Driving-Test-OOP.git
cd Car-Simulation-Driving-Test-OOP
g++ main.cpp -o driving-test -std=c++14
./driving-test
```

The demo password is set in `checkPassword()` in `main.cpp`.

## Screenshot

![Answering questions](B.png)

## Author

[Jawad Ur Rehman](https://github.com/jawadurrehman48)
