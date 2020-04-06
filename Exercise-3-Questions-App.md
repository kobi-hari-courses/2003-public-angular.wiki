# Exercise 3 - Questions App
## Description
Write an angular application that presents a list of questions and allow you to answer each one individually, and get the results of your exam as you go. In this exercise we will practice RxJS and the Router.

## Steps
### Step 1 - Model
Define a `Core` Module, and inside it define a `Question` Model with the following properties: 
- `caption: string`
- `answers: string[]`
- `correctAnswerIndex: number`
- `userAnswerIndex: number | null`

Also define a list of question objects, this will be out exam.

### Step 2 - Service
Define a service that will expose the list of questions and allow to answer them
- `getAllQuestions(): Promise<Question[]>` : returns all the question objects
- `getQuestionByIndex(index: number): Promise<Question>`:  returns a single question object
- `answerQuestion(questionIndex: number, answerIndex: number): Promise<void>`: sets the user answer index of a specific question

### Step 3 - Main App
Define the router, and a navigation panel allowing to go to the questions list. make sure you support 2 routes:
- `questions` - showing all the questions
- `question/:id` - showing a specific question and allowing to answer it


### Step 4 - List component
Define a component presenting all the questions
- If the question was answered, write the answer as well
- If the question was answered, also paint it red\green according to if the answer was correct

### Step 5 - Single question component
Define a component that shows a specific question
- Present all the answers
- When the user clicks on an answer, run `answerQuestion` in the service
- Navigate to the next question automatically

### Step 6 - Guard
Define a guard, that does the following
- If the question does not exist (the index is too high or low) - navigate to the list page
- If the question was already answered - navigate to the list page

That's it :-)


