# ScentMatch-AI

ScentMatch-AI is a web application designed to provide personalized perfume recommendations using AI-driven technology. By analyzing user preferences and profiles, the application generates tailored marketing copy and suggests perfumes that match individual tastes.

## Features
- **Personalized Recommendations**: Utilizes user profiles to suggest perfumes based on personality, mood, and occasions.
- **AI-Driven Marketing Copy**: Generates engaging marketing content for recommended perfumes using OpenAI's language model.
- **User Profile Mapping**: Converts user inputs into structured profiles for better recommendations.

## Installation
To set up the project locally, follow these steps:

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd ScentMatch-AI
   ```

2. Set up a virtual environment and install dependencies:
   ```bash
   cd backend
   python -m venv venv
   source venv/bin/activate  # On Windows use `venv\Scripts\activate`
   pip install -r requirements.txt
   ```

3. Set up environment variables:
   - Create a `.env` file in the backend directory and add your OpenAI API key:
     ```
     OPENAI_API_KEY=your_api_key_here
     ```

## Usage
To run the application, execute the following commands:

1. Start the backend server:
   ```bash
   cd backend
   uvicorn main:app --reload --port 8000
   ```

2. Start the frontend development server:
   ```bash
   cd frontend
   npm run dev -- --host
   ```

3. Open your browser and navigate to `http://localhost:8000` to interact with the application.

## Contributing
Contributions are welcome! Please follow these steps to contribute:
1. Fork the repository.
2. Create a new branch for your feature or bug fix.
3. Make your changes and commit them.
4. Push to your branch and create a pull request.

## License
This project is licensed under the MIT License. See the LICENSE file for details.# ScentMatch-AI
