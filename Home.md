# Welcome to the Incident-Genie wiki!

# Abstract:
In construction sites, health and safety incident and observation reporting is often hindered by the use of paper-based forms, leading to delays in data collection and analysis. Our hackathon project aims to digitise and automate the process of form creation, significantly reducing the time and effort required to generate customised forms for incident and observation reporting. Leveraging local browser-based Gemma for initial workflow improvement and Google Gemini's Large Language Model for dynamic form generation, our solution transforms user-provided workflow descriptions into tailored digital forms. This innovation not only accelerates form creation from weeks to minutes but also enhances data accuracy and reporting efficiency. The system's iterative learning capabilities further refine form generation, streamlining the health and safety reporting process on construction sites.

# Solution Design
Our solution consists of three main components:

## 1. Workflow Description and Improvement
User Input: The user provides a textual description of their incident/observation reporting workflow.
Gemma Integration: Gemma runs locally on the browser to process and rewrite the workflow description, suggesting improvements for clarity and completeness.
User Confirmation: The user reviews and confirms the improved workflow description.
## 2. Dynamic Form Generation
Workflow Submission: Upon user confirmation, the workflow description is submitted to the backend.
Google Gemini Integration: The Google Gemini Large Language Model interprets the workflow description and generates dynamic questions of various types (long text, short text, multiple choice, boolean, image/document upload).
Form Creation: A preliminary form is automatically generated based on the interpreted workflow.
## 3. Form Customization and Release
Form Customization Interface: The user is presented with an interface to reorder questions, modify presentation and verbiage, and adjust answer options.
User Customization: Users customise the form to their satisfaction.
Form Release: Once finalised, the form is saved and released to end users for incident and observation reporting.

## Additional Features :
Automated Information Extraction: Over time, the system learns from user inputs and previously generated forms. When users input an incident/observation description, the system automatically extracts details, fills out the form, and prompts the user only for missing or unverified information.
Continuous Improvement: The system uses data from completed forms and user feedback to continuously fine-tune the form generation process, ensuring more accurate and efficient workflows.

## Benefits
Time Efficiency: Reduces form creation time from 3 weeks to 15 minutes.
Accuracy and Consistency: Ensures accurate data capture with standardised, dynamic forms.
User-Friendly: Simplifies the customization process with an intuitive interface.
Scalability: Adapts to various incident and observation reporting workflows, making it scalable across different construction sites and projects.

## Demo Link:
https://www.loom.com/share/9fb701151492466680545ab208be325b?sid=28a2b91b-91bc-4350-99ae-8bac5a48cc92

## Architecture:

![Incident_Genie_Architecture](https://github.com/VaibhaviTauras/Incident-Genie/assets/174100994/2a052b89-ac5f-482f-b456-57492af3e887)

This architecture facilitates dynamic safety form generation for construction sites. Admins define workflows for new forms, optionally using a local Google Gemma instance for optimization. The backend processes workflows and interacts with Google Gemini API to generate dynamic form questions. Form structures are stored in Firestore. Users interact with existing forms and submit completed forms, which along with user feedback, are used to potentially improve Google Gemma's accuracy through a separate Finetune Gemma model. This system offers flexibility, scalability, and the ability to continuously improve form generation based on user interactions.