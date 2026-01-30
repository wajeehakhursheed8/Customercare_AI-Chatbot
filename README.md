# CuFAQ Chatbot with NLP
A simple yet intelligent FAQ chatbot built using SpaCy and Gradio that uses semantic similarity to match user queries with predefined questions and answers.stomercare_AI-Chatbot

Overview:
This project demonstrates natural language processing (NLP) capabilities by creating a chatbot that can understand and respond to user questions even when they're phrased differently from the original FAQ entries. Instead of relying on exact keyword matching, it uses word embeddings and cosine similarity to find the most relevant answer.

Features:
Semantic Understanding: Uses SpaCy's medium English model (en_core_web_md) with word vectors to understand meaning rather than just keywords
Similarity Matching: Employs cosine similarity to find the best matching FAQ
Interactive Interface: Built with Gradio for an easy-to-use web interface
Case Insensitive: Handles user input regardless of capitalization
Confidence Threshold: Only returns answers when similarity score exceeds 75%

Technologies Used:
Python: Core programming language
SpaCy: NLP library for text processing and word embeddings
Gradio: Framework for creating the web interface
NumPy: Numerical computations
scikit-learn: Cosine similarity calculations

Installation:

Clone this repository:
git clone https://github.com/yourusername/faq-chatbot.git
cd faq-chatbot

Install required packages:
pip install spacy gradio numpy scikit-learn

Download the SpaCy language model:
python -m spacy download en_core_web_md

Project Structure:

faq-chatbot/
│
├── Chatbotfinal.ipynb    # Main notebook with chatbot implementation
├── faqs_data1.txt        # FAQ dataset (questions and answers)
└── README.md             # Project documentation

How It Works:
Data Loading: Reads FAQ questions and answers from a text file
Vectorization: Converts all FAQ questions into numerical vectors using SpaCy's word embeddings
User Input Processing: When a user asks a question, it's converted to lowercase and vectorized
Similarity Calculation: Computes cosine similarity between user input and all FAQ questions
Response Selection: Returns the answer with the highest similarity score (if above threshold)

Usage:
Running in Google Colab
Upload your notebook to Google Colab
Upload your FAQ data file when prompted
Run all cells
Interact with the Gradio interface

Limitations:
Requires questions to be semantically similar to FAQ entries
Limited to the knowledge in the FAQ dataset
May struggle with very short or ambiguous queries
Requires SpaCy's medium model (larger download size)

Future Improvements:
 Add support for multiple languages
 Implement conversation history
 Add feedback mechanism to improve responses
 Integrate with a larger knowledge base
 Add fallback to web search for unknown questions
 Implement user authentication and personalization

License:
This project is open source and available under the MIT License.

Acknowledgments:
SpaCy for the excellent NLP library
Gradio for the simple interface framework
Google Colab for providing free computational resources

Note: This is a learning project created for educational purposes to understand NLP and chatbot development.❤
