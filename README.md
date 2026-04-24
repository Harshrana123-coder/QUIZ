# Quiz Leaderboard System

## Setup
1. Replace `YOUR_REG_NO` in `QuizLeaderboardApp.java` with your actual registration number.

## Run
```bash
mvn clean package
java -jar target/quiz-leaderboard-1.0.0-jar-with-dependencies.jar
```

## How it works
- Polls `/quiz/messages` 10 times (poll 0–9) with a 5-second delay between each call
- Deduplicates events using `roundId + participant` as a unique key
- Aggregates total score per participant
- Sorts leaderboard by `totalScore` descending
- Submits to `/quiz/submit` exactly once