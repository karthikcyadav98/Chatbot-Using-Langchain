# Chatbot-Using-Langchain

## About The Project

Welcome to LangChain ChatBot, a streamlined chat application powered by LangChain and OpenAI. Engage in dynamic conversations by entering your queries and witnessing the model's responses. The app is built using Streamlit, providing an intuitive interface for an immersive language interaction experience. Join the conversation and explore the possibilities of natural language processing!

> **Note**: The original `text-davinci-003` model has been deprecated by OpenAI. Consider using `gpt-3.5-turbo-instruct` as an alternative in `app.py`.

## Built With

- LangChain
- langchain-openai
- OpenAI
- Streamlit
- python-dotenv

## Getting Started

This will help you understand how you may give instructions on setting up your project locally.
To get a local copy up and running follow these simple example steps.

## Installation Steps

### Option 1: Installation from GitHub

Follow these steps to install and set up the project directly from the GitHub repository:

1. **Clone the Repository**
   - Open your terminal or command prompt.
   - Navigate to the directory where you want to install the project.
   - Run the following command to clone the GitHub repository:
     ```
     git clone https://github.com/karthikcyadav98/Chatbot-Using-Langchain.git
     ```

2. **Create a Virtual Environment** (Optional but recommended)
   - It's a good practice to create a virtual environment to manage project dependencies. Run the following command:
     ```
     conda create -p <Environment_Name> python==<python version> -y
     ```

3. **Activate the Virtual Environment** (Optional)
   - Activate the virtual environment based on your operating system:
     ```
     conda activate <Environment_Name>/
     ```

4. **Install Dependencies**
   - Navigate to the project directory:
     ```
     cd [project_directory]
     ```
   - Run the following command to install project dependencies:
     ```
     pip install -r requirements.txt
     ```

5. **Run the Project**
   - Start the project by running the Streamlit app:
     ```
     streamlit run app.py
     ```

6. **Access the Project**
   - Open your web browser and navigate to `http://localhost:8501` to access the chatbot.

## API Key Usage

This project utilizes the OpenAI API for generating responses. To run the chatbot, you'll need to obtain an API key from OpenAI. Follow the steps below to set up your API key:

## Obtaining an OpenAI API Key

- Sign Up on OpenAI Platform:
  - If you don't have an account, sign up on the OpenAI platform.

- Create a New API Key:
  - Once logged in, navigate to the API section or dashboard.
  - Create a new API key by following the on-screen instructions.
- Copy Your API Key:
  - After creating the API key, copy it from the OpenAI platform.

## Adding API Key to the Project

- Create a .env File:
  - In the project's root directory, create a file named .env.

- Add API Key to .env:
  - Open the `.env` file in a text editor.
  - Add the following line, replacing your-api-key with the actual API key:
  - ```sh
    OPENAI_API_KEY=your-api-key
    ```
  - Save the file.

## Using the API Key in the Project

The project automatically reads the API key from the .env file using the python-dotenv library. Once the key is added to the .env file, the chatbot will use it to interact with the OpenAI API.

Note: Ensure the .env file is kept secure and not shared publicly, as it contains sensitive information.

## License

Distributed under the MIT License. See `LICENSE.txt` for more information.
