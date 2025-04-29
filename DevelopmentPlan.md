# Development Plan

[Home](Home.md)

## Iteration 1: Foundation & Basic Upload

### Goal

Setup project structures, basic UI layout, and enable uploading & displaying simple text notes without AI interaction. Establish the core frontend-backend connection.

### Collaboration Focus

Defining the first API endpoint (text upload), setting up shared repository and basic project standards.

### Tasks & Potential Allocation

#### Person 1 & 2 (Backend Focus)

- Setup Python FastAPI project structure.
- Implement basic API endpoint (`/upload/text`) to receive plain text. For now, it could just store it in memory for the session or echo it back.
- Define Pydantic models for request/response.
- Setup backend dependencies (requirements.txt / pyproject.toml).
- Configure basic CORS for frontend interaction.

#### Person 3 & 4 (Frontend Focus)

- Setup React + TypeScript project structure (e.g., using Vite).
- Implement basic routing (if needed).
- Create main UI layout components (e.g., sidebar placeholder, main content area).
- Build a simple text input/textarea component for uploading notes.
- Implement the frontend logic to send text data to the `/upload/text` backend endpoint.
- Display the uploaded/echoed text simply.
- Setup frontend dependencies (package.json).

#### Person 5 (Coordinator/Infra/Integration)

- Setup shared Git repository (GitHub/GitLab) with basic README.
- Ensure consistent development environments (e.g., Node/Python versions).
- Facilitate the API definition discussion between frontend and backend pairs.
- Ensure basic frontend-backend communication works locally.
- Research/prepare LLM API key handling strategy (how keys will be managed securely - even if just environment variables for now).

## Iteration 2: Core AI Q&A on Text Notes

### Goal

Integrate with an LLM API. Enable users to ask questions based on the previously uploaded text note and see the AI's response.

### Collaboration Focus

Defining the Q&A API endpoint, managing API keys, establishing the data flow for context + query.

### Tasks & Potential Allocation

#### Person 1 (Backend - AI Core)

- Integrate LLM API client library (e.g., OpenAI, Gemini).
- Implement a service/module to handle interaction with the LLM (sending prompts, receiving responses).
- Manage API key securely (e.g., using environment variables).

#### Person 2 (Backend - API Logic)

- Implement Q&A API endpoint (`/query/text`). Takes a user query and identifier for the relevant text note.
- Retrieve the stored text note context.
- Construct the prompt (combining context + user query).
- Call the AI Core service.
- Return the LLM's response.
- Refine in-memory storage if needed.

#### Person 3 (Frontend - Input/State)

- Build the chat input component for users to type questions.
- Manage chat history state within React.
- Trigger API call to `/query/text` when the user submits a question.

#### Person 4 (Frontend - Display)

- Build the component to display the chat history (user queries and AI responses).
- Handle loading states while waiting for the AI response.
- Update chat display when a response is received.

#### Person 5 (Integration/Coordination)

- Ensure smooth data flow between frontend input -> backend API -> LLM -> backend response -> frontend display.
- Troubleshoot integration issues.
- Update README with setup instructions (including API keys).
- Facilitate Q&A API refinement discussions.

## Iteration 3: PDF Upload & Basic UI Polish

### Goal

Add functionality to upload PDF documents, extract their text, allow Q&A based on them, and apply initial styling/UI improvements.

### Collaboration Focus

Agreeing on UI library/styling approach, updating upload API, handling different document types in the backend.

### Tasks & Potential Allocation

#### Person 1 (Backend - PDF Handling)

- Research and integrate a Python library for PDF text extraction (e.g., PyPDF2, pdfminer.six).
- Implement logic to extract text content from uploaded PDF files.

#### Person 2 (Backend - API Expansion)

- Modify upload endpoint(s) to handle PDF files alongside text notes (or create a new `/upload/pdf` endpoint).
- Update backend storage/referencing to manage different document types and their extracted text.
- Ensure the Q&A endpoint can use context from PDFs.

#### Person 3 (Frontend - Upload UI)

- Update the frontend upload component to allow selecting PDF files.
- Modify frontend API calls to use the updated/new upload endpoint(s).
- Potentially add a simple display showing the list of uploaded documents (by name).

#### Person 4 (Frontend - UI Polish)

- Introduce a basic UI component library (e.g., Material UI, Chakra UI, Ant Design) or apply custom CSS for better styling.
- Improve the layout and appearance of the chat interface and overall application.
- Ensure responsiveness is considered.

#### Person 5 (Integration/Cross-functional)

- Ensure PDF upload and Q&A flow works end-to-end.
- Help coordinate the choice and consistent application of the UI library/styling.
- Assist where bottlenecks occur (e.g., debugging PDF extraction, refining UI components).
- Update documentation.
