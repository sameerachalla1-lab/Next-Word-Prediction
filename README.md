NLP Next Word Prediction System

An interactive, beginner-friendly project that demonstrates Next Word Prediction for Multiple Sentences using Natural Language Processing (NLP) and simple N-gram language models.

Features

- Predicts possible next words based on user input.
- Supports multiple sentence inputs.
- Uses Bigram and Trigram models.
- Includes a sample training dataset with multiple sentences.
- Displays up to three possible next-word predictions.
- Uses word frequency to rank predictions.
- Provides a simple and easy-to-understand NLP demonstration.

Project Files

- "Next_Word_Prediction.ipynb" — Python project notebook.
- "Project_Demo.mp4" — Video demonstration of the project.
- "README.md" — Project description and instructions.

Technologies Used

- Python
- Natural Language Processing (NLP)
- Google Colab
- Regular Expressions
- Bigram and Trigram Language Models

How to Run the Project

1. Open the Google Colab website.
2. Upload or open the project notebook.
3. Run the Python code.
4. Enter a sentence when prompted.
5. Enter multiple sentences one by one.
6. Type "END" to finish entering sentences.
7. View the predicted next words.

How It Works

The project uses a simple statistical language modelling technique called the N-gram model.

1. Text Preprocessing

The input sentences are converted into lowercase words using tokenization.

2. Bigram Model

The Bigram model identifies the most frequently occurring next word based on the previous one word.

3. Trigram Model

The Trigram model predicts the next word based on the previous two words.

4. Next Word Prediction

The system first checks the Trigram model. If a matching pattern is unavailable, it uses the Bigram model to find possible next words.

5. Output

The system displays up to three possible next words along with their occurrence frequencies.

Sample Input

I love
Machine learning is
Python is
Students learn

Sample Output

The system displays possible next-word predictions based on the patterns available in its training dataset.

Project Demonstration

A video demonstration of the project is included in this repository.

Learning Outcomes

- Understanding basic Natural Language Processing concepts.
- Learning how text tokenization works.
- Understanding Bigram and Trigram models.
- Implementing frequency-based next-word prediction using Python.
- Practising Python programming and GitHub project management.

Limitations

- Predictions depend on the training dataset.
- The system uses frequency-based statistical methods.
- It is a basic educational project, not a large trained AI language model.
- Predictions may not be available for unfamiliar word combinations.

Conclusion

This project demonstrates how Natural Language Processing can be used to predict the next word in a sentence using simple statistical language models. It provides a practical introduction to text processing and basic language prediction techniques.

---

Project Type: Mini Project
Domain: Natural Language Processing (NLP)
Programming Language: Python
Platform: Google Colab