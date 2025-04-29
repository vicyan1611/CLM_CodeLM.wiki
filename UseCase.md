# Use Case Document

## Core Learning & Understanding Use Cases:

1. Concept Explainer:

   - Scenario: A student uploads lecture notes (PDF/Google Doc) and a textbook chapter (PDF) about data structures. They are confused about AVL trees.
   - Use Case: Ask the app, "Explain AVL trees and their rotation mechanism based on the provided lecture notes and Chapter 4 of the textbook." The app synthesizes information only from those sources to provide a focused explanation.
   - Benefit: Targeted, source-grounded explanations without wading through generic web results. Reinforces learning from course materials.

2. Technical Documentation Navigator:

   - Scenario: A student is working with a new library/API for a project and uploads its documentation (PDF or web link).
   - Use Case: Ask, "Summarize the purpose of the XYZ module based on the documentation" or "Find the section explaining authentication methods."
   - Benefit: Quickly understand and navigate complex technical docs, saving time compared to manual searching.

3. Algorithm & Theory Q&A:
   - Scenario: Uploading lecture slides (PDF) and notes (text) on algorithms.
   - Use Case: Ask, "What is the time complexity of Quicksort mentioned in the lecture slides?" or "Compare the descriptions of Dijkstra's algorithm in my notes versus the online article (web link)."
   - Benefit: Verify understanding and find specific technical details quickly within the context of course materials.

## Assignment & Project Assistance Use Cases:

1. Assignment Deconstruction:

   - Scenario: A student uploads the project assignment brief (PDF/Google Doc).
   - Use Case: Ask, "Summarize the main requirements for Project 1" or "List all the deliverables mentioned in the assignment brief."
   - Benefit: Quickly grasp assignment expectations and requirements.

2. Connecting Concepts to Assignments:
   - Scenario: Uploading an assignment brief and relevant lecture notes/textbook chapters.
   - Use Case: Ask, "Which concepts from Lecture 5 notes are most relevant to implementing Task 2 of the assignment?"
   - Benefit: Helps students bridge the gap between theoretical knowledge and practical application for their assignments. (Note: Focus on identifying relevant concepts, not generating code solutions).

## Study & Revision Use Cases:

1. Personalized Study Guide Generation:

   - Scenario: Uploading notes, lecture slides, and relevant articles for an upcoming exam.
   - Use Case: Ask, "Create a summary of key topics covered in lectures 3-5" or "Generate potential short-answer questions about Machine Learning Basics based only on the provided materials."
   - Benefit: Creates tailored revision materials directly from the student's own study resources.

2. Definition & Terminology Finder:

   - Scenario: Studying for an exam with many new terms scattered across notes and readings.
   - Use Case: Ask, "What is the definition of 'gradient descent' according to the uploaded textbook chapter?" or "Find all mentions of 'Big O notation' across my notes and the linked tutorial."
   - Benefit: Quickly consolidate definitions and track the usage of key terms across different sources.

3. Research Paper Digestion:
   - Scenario: CS students often need to read research papers. Upload a paper (PDF).
   - Use Case: Ask, "Summarize the abstract and methodology of this paper" or "What are the main contributions listed in this paper?"
   - Benefit: Speeds up the process of understanding dense academic papers relevant to their coursework or projects.

## UI/UX Focused Considerations (Integrating into Use Cases):

- Source Highlighting: When the app answers, it should ideally indicate which uploaded source(s) and potentially which part(s) of the source provided the information. This is crucial for trust and verification and enhances the polished UX.
- Clear Input Management: Easy uploading and management of PDFs, links, notes, and Google Docs connections. Clear indication of which documents are currently "active" or being used as the context.
- Intuitive Querying: Simple, natural language interface for asking questions. Perhaps suggest common query types (Summarize, Explain, Find, Compare).
