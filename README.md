# LLM Application Using LCEL and Groq API

This project demonstrates a simple LLM-powered application using **LangChain Expression Language (LCEL)**, **FastAPI** (via LangServe), and **Streamlit**. It uses the **Groq API** for ultra-fast inference with the `Gemma2-9b-It` model to perform text translation.

## 📁 Project Structure

- **`serve.py`**: A FastAPI backend server that exposes a LangChain translation chain as a REST API endpoint using LangServe.
- **`client.py`**: A Streamlit frontend application that provides a user interface to interact with the translation API.
- **`requirements.txt`**: A list of Python dependencies required to run the project.
- **`simplellmLCeL.ipynb`**: A Jupyter Notebook for experimenting and testing LangChain and LCEL components.
- **`.env`**: Configuration file for storing environment variables (like your API key).

## ✨ Features

- **Fast Inference**: Utilizes Groq's API for low-latency LLM responses.
- **LangServe Integration**: Easily turns a LangChain LCEL chain into a production-ready API endpoint (`/chain/invoke`).
- **Streamlit UI**: Provides an interactive and easy-to-use web interface for users to input text and receive translations.

## ⚙️ Prerequisites

- Python 3.8+
- A [Groq API Key](https://console.groq.com/keys)

## 🚀 Installation & Setup

1. **Clone or Download the Repository:**
   Navigate to the project directory in your terminal.

2. **Set up the Environment Variable:**
   Make sure you have a `.env` file in the root directory and add your Groq API key:
   ```env
   GROQ_API_KEY="your_groq_api_key_here"
   ```

3. **Install Dependencies:**
   Install the required packages using `pip`:
   ```bash
   pip install -r requirements.txt
   ```

## 🏃‍♂️ How to Run the Application

This application requires both the FastAPI backend and the Streamlit frontend to be running simultaneously.

### 1. Start the FastAPI Server
Run the backend server to expose the LangChain API endpoint.
```bash
python serve.py
```
*The server will start on `http://127.0.0.1:8000` and the LangServe endpoint will be available at `/chain`.*

### 2. Start the Streamlit Frontend
In a new terminal window (within the same project directory and Python environment), run the Streamlit app.
```bash
streamlit run client.py
```
*The Streamlit interface will open in your default web browser.*

## 💡 Usage
Once both servers are running, open the Streamlit web interface. Enter the text you wish to translate into the input field and hit enter. The text will be sent to the backend, translated using the Groq API (currently configured to translate to French), and the response will be displayed on the screen.
