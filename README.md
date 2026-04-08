# Build AI

## Project Overview
Build AI is a local AI system designed to assist in the generation of 3D models for temporary construction facilities and facilitate dialogue related to construction projects. This project leverages FastAPI for backend services and various AI libraries for 3D model generation.

## Architecture
The architecture of the Build AI project comprises a FastAPI backend that handles requests and processes inputs from the user. It integrates with Ollama and Chroma for AI functionalities.

## Setup Instructions
1. Clone the repository:
   ```bash
   git clone https://github.com/sjssliusong/Build-AI.git
   cd Build-AI
   ```
2. Install backend dependencies:
   ```bash
   pip install -r backend/requirements.txt
   ```
3. Start the backend server:
   ```bash
   uvicorn backend.main:app --reload
   ```
4. Set up the frontend:
   ```bash
   cd frontend
   npm install
   npm start
   ```
