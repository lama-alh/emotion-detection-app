# Emotion Detection Web App

An AI-powered web application that analyzes English text and detects the emotions it expresses, built with **Python**, **Flask**, and **IBM Watson NLP**.

This project is the final project for the IBM course **Build & Deploy AI Applications with Python & Flask** on Coursera.

## Features

- Detects five emotions: **joy, anger, sadness, fear, and disgust**
- Shows the score for each emotion and highlights the **dominant emotion**
- Handles empty and invalid input with a clear error message
- Packaged as a reusable Python module (`EmotionDetection`)
- Covered by unit tests for all five emotions
- Server code scores **10/10 with Pylint**

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Python |
| Web framework | Flask |
| AI / NLP | IBM Watson NLP (Emotion Predict) |
| Frontend | HTML, JavaScript |
| Testing | unittest |
| Code quality | Pylint |

## Project Structure

```
├── EmotionDetection/
│   ├── __init__.py
│   └── emotion_detection.py   # Calls Watson NLP and formats the emotion scores
├── static/
│   └── mywebscript.js         # Sends the text to the server and shows the result
├── templates/
│   └── index.html             # Web interface
├── server.py                  # Flask server
├── test_emotion_detection.py  # Unit tests
└── requirements.txt
```

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/lama-alh/oaqjp-final-project-emb-ai.git
   cd oaqjp-final-project-emb-ai
   ```
2. Install the dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Run the server:
   ```bash
   python server.py
   ```
4. Open `http://localhost:5000` in your browser, enter some text, and click **Run Sentiment Analysis**.

> **Note:** The app calls the Watson NLP endpoint provided in the IBM Skills Network lab environment, so the analysis works when the app runs inside that environment.

## Example

**Input:**
```
I am so happy I am doing this.
```

**Output format** (each score is a value between 0 and 1):
```
For the given statement, the system response is 'anger': <score>, 'disgust': <score>,
'fear': <score>, 'joy': <score> and 'sadness': <score>. The dominant emotion is joy.
```

<!-- Add a screenshot of the running app here:
![App screenshot](screenshot.png)
-->

## Running the Tests

```bash
python -m unittest test_emotion_detection.py
```

## License

This project is licensed under the Apache License 2.0. See [LICENSE](LICENSE) for details.
