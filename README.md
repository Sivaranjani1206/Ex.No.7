# Ex.No.7 – Develop a prompt-based application tailored to their personal needs, fostering creativity and practical problem-solving skills while leveraging the capabilities of large language models.

## Aim

To develop a prompt-based application using ChatGPT - To demonstrate how to create a prompt-based application to organize daily tasks, showing the progression from simple to more advanced prompt designs and their corresponding outputs.

## AI Tools Required

1. **ChatGPT:** Used to design prompts, generate responses and improve the assistant's functionality.
2. **Large Language Model (LLM):** Used to understand natural language instructions and generate context-based outputs.
3. **Python:** Used optionally to create a basic application interface and process user inputs.
4. **Text Editor / IDE:** Used to prepare, modify and organize the prompts.
5. **Internet Connection:** Required to access online AI services.
6. **Calendar or Reminder Service (Optional):** Can be integrated to manage actual events and notifications.

## Explanation

Prompt: "Design a personal productivity assistant that can help manage daily tasks, schedule reminders, suggest wellness tips, and answer general queries. The assistant should interact using natural language and be adaptable to the user’s changing preferences over time." Procedure:

1. Define the core requirements of a personal productivity assistant.
2. Identify and construct appropriate prompts for each task using an LLM (e.g., ChatGPT).
3. Simulate natural user interaction through a simple interface or command-line system.
4. Collect feedback or inputs from users and adapt responses accordingly.
5. (Optional) Integrate basic memory to simulate preference adaptation. EXPECTED OUTPUT: - (attached the drive link) Output (Example Response by LLM): Personal Productivity Assistant Features:
6. Daily Task Manager: o Accept tasks via natural language (e.g., "Remind me to call mom at 6 PM"). o Organize tasks by priority and deadline. o Provide daily summaries and pending items.
7. Smart Scheduler: o Schedule events and set reminders using contextual understanding. o Notify user of overlapping appointments or free time slots.
8. Wellness Tips Generator: o Suggest daily wellness advice (hydration, exercise, screen-time breaks). o Adapt suggestions based on past user preferences and responses.

## 1. Introduction

A Personal Productivity Assistant is an AI-powered application designed to help users organize their everyday activities, manage time and complete important responsibilities. It uses Large Language Models to understand instructions written in natural language and generate suitable responses.

College students often need to manage assignments, laboratory records, examinations, presentations and personal activities. Managing all these responsibilities manually can become difficult. A prompt-based assistant provides a simple way to organize these activities through normal conversations.

The application accepts user instructions, identifies the required task and generates structured information such as task lists, priority levels, study schedules and reminders. It can also modify its suggestions when the user provides additional information or feedback.

The main purpose of this application is to demonstrate how prompt engineering can convert a general-purpose language model into a useful assistant for a specific real-world requirement.

## 2. Objectives

1. To develop a prompt-based personal productivity assistant using ChatGPT.
2. To understand how Large Language Models process natural language instructions.
3. To organize academic and personal activities systematically.
4. To identify important tasks based on priority and deadlines.
5. To generate daily and weekly schedules.
6. To provide reminder-related information for upcoming activities.
7. To generate simple wellness suggestions for maintaining a balanced routine.
8. To answer academic and general questions.
9. To modify generated responses according to user feedback.
10. To demonstrate the use of contextual information in prompt design.
11. To compare simple prompts with advanced prompt structures.
12. To understand the advantages and limitations of AI-assisted productivity applications.

## 3. System Requirements

### Hardware Requirements

- Computer or laptop.
- Minimum 4 GB RAM recommended for basic usage.
- Keyboard and display.
- Internet connectivity.

### Software Requirements

- Operating System: Windows / Linux / macOS.
- AI Platform: ChatGPT.
- Programming Language: Python (optional).
- Development Environment: VS Code / IDLE / any text editor.
- Browser: Chrome, Edge or Firefox.

## 4. Functional Requirements

The assistant is divided into different functional modules.

**1. Daily Task Management**
- Accept activities through natural language.
- Organize activities into a task list.
- Identify completed and pending tasks.
- Arrange activities according to importance.
- Generate daily task summaries.

**2. Priority Management**
- Identify urgent and important activities.
- Consider deadlines supplied by the user.
- Separate immediate and flexible tasks.
- Suggest a suitable order of completion.

**3. Smart Scheduling**
- Prepare daily and weekly timetables.
- Allocate time for assignments and revision.
- Include short breaks and personal time.
- Identify overlapping events when schedule details are provided.
- Suggest alternative time slots.

**4. Reminder Management**
- Understand reminder-related instructions.
- Identify activity names, dates and times.
- Organize upcoming reminders.
- Allow users to modify reminder details.
- Display a list of pending activities.

**5. Wellness Guidance**
- Suggest simple daily wellness habits.
- Encourage regular breaks during study sessions.
- Provide general time-management suggestions.
- Include sleep, hydration and relaxation reminders.
- Adapt suggestions according to user preferences.

**6. General Query Assistance**
- Answer academic and general questions.
- Explain difficult concepts in simple language.
- Generate summaries and important points.
- Provide examples for better understanding.
- Support basic problem-solving activities.

**7. Feedback and Personalization**
- Accept additional instructions from users.
- Modify previous responses.
- Use available conversation context.
- Adjust schedules according to updated preferences.
- Maintain consistency in repeated interactions.

## 5. System Architecture

The application follows a simple input-processing-output architecture.

**Working Flow:**

```text
       USER
         |
         v
  Natural Language Input
         |
         v
   Prompt Processing
         |
         v
 Large Language Model
      (ChatGPT)
         |
         v
  Task Identification
         |
         v
  Select Required Module
         |
   +-----+------+---------+
   |            |         |
   v            v         v
Task Manager  Scheduler  Wellness
   |            |         |
   +------------+---------+
                |
                v
       Response Generation
                |
                v
        Display Output
                |
                v
       User Feedback
                |
                v
       Prompt Modification
                |
                v
       Improved Response
```

### Architecture Explanation

1. **User Input:** The user enters an instruction using natural language.
2. **Prompt Processing:** The instruction is organized into a suitable prompt.
3. **LLM Processing:** ChatGPT interprets the prompt and identifies the requested task.
4. **Module Selection:** The request is handled through the relevant productivity function.
5. **Response Generation:** The LLM prepares a structured response.
6. **Output Display:** The generated information is presented to the user.
7. **Feedback:** The user can provide corrections or additional preferences.
8. **Prompt Modification:** The prompt is updated to generate a more suitable response.

## 6. Procedure

1. Identify the purpose of the personal productivity assistant.
2. List the essential features required for daily activity management.
3. Select ChatGPT as the primary language model.
4. Prepare a basic prompt describing the assistant's role.
5. Divide the application into task management, scheduling, reminders, wellness and query-handling modules.
6. Create separate prompts for each module.
7. Provide sample user instructions to the language model.
8. Observe the generated responses and identify areas for improvement.
9. Add context, role instructions and output formats to improve the prompts.
10. Compare the responses generated by simple and advanced prompts.
11. Provide feedback to modify unsuitable responses.
12. Test the combined assistant with different user requirements.
13. Evaluate the clarity, relevance and completeness of the outputs.
14. Document the prompts and their corresponding sample responses.

## 7. Implementation and Outputs

The application is implemented using multiple prompts. Each prompt focuses on a particular productivity requirement. The following modules demonstrate how the assistant can handle different everyday situations.

### Module 1: Basic Personal Productivity Assistant

**Prompt:**

"Act as a personal productivity assistant. Help me organize my everyday activities and provide useful suggestions to complete them efficiently."

**Expected Output:**

Hello! I can help you manage your daily activities through the following features:

- Prepare a list of activities.
- Identify important tasks.
- Create daily schedules.
- Organize upcoming deadlines.
- Suggest suitable breaks.
- Answer general questions.
- Review completed and pending activities.

**Observation:**

The basic prompt introduces the role of the assistant and identifies its primary functions. It generates a general response without requiring detailed user information.

### Module 2: Daily Task Manager

**Prompt:**

"Act as a task management assistant. Organize the following activities into a clear task list: complete a programming assignment, revise mathematics, prepare presentation slides, organize notes and submit a laboratory record. Separate the tasks based on their importance."

**Expected Output:**

| Task | Priority | Suggested Action |
|---|---|---|
| Submit laboratory record | High | Complete before the deadline |
| Complete programming assignment | High | Allocate focused working time |
| Revise mathematics | Medium | Practise important problems |
| Prepare presentation slides | Medium | Arrange the main content |
| Organize notes | Low | Complete during available time |

**Observation:**

The assistant converts an unorganized list of activities into a structured task list. It helps the user identify which activities need attention first.

### Module 3: Deadline-Based Task Organizer

**Prompt:**

"Arrange my activities according to their deadlines. Highlight tasks that must be completed first and provide a short explanation for the order."

**Expected Output:**

**Immediate Tasks**
- Activities with deadlines approaching soon.
- Assignments that must be submitted first.

**Upcoming Tasks**
- Activities scheduled for the next few days.
- Examination preparation and project work.

**Flexible Tasks**
- Activities without an immediate deadline.
- General organization and revision work.

**Observation:**

The assistant classifies activities according to the deadlines supplied by the user. This helps in planning work systematically and avoiding missed responsibilities.

### Module 4: Smart Study Scheduler

**Prompt:**

"Create a realistic study timetable for a college student. Include assignment completion, examination preparation, revision, short breaks and personal time. Present the schedule in a table."

**Expected Output:**

| Time | Activity |
|---|---|
| 5:00 PM – 5:45 PM | Revise classroom topics |
| 5:45 PM – 6:00 PM | Short break |
| 6:00 PM – 7:00 PM | Complete assignments |
| 7:00 PM – 7:30 PM | Personal time |
| 7:30 PM – 8:00 PM | Practise important questions |
| 8:00 PM – 8:15 PM | Review completed work |

**Observation:**

The assistant distributes activities across available time and includes breaks. The timetable can be modified according to the user's actual college hours and preferences.

### Module 5: Reminder and Event Organizer

**Prompt:**

"Act as a reminder assistant. Convert these instructions into a structured reminder list: submit the assignment on Tuesday, attend a project meeting on Wednesday at 3 PM and revise examination portions on Thursday evening."

**Expected Output:**

| Activity | Day / Time | Category |
|---|---|---|
| Submit assignment | Tuesday | Academic deadline |
| Project meeting | Wednesday, 3 PM | Scheduled event |
| Revise examination portions | Thursday evening | Study reminder |

**Observation:**

The assistant identifies the activities and their corresponding time details. It organizes upcoming events in a readable format.

*Note: Actual notifications require integration with a reminder service or calendar application. A language model prompt alone only generates reminder information.*

### Module 6: Wellness Tips Generator

**Prompt:**

"Act as a general wellness assistant. Suggest practical daily habits for a college student who spends considerable time studying. Keep the suggestions simple and easy to follow."

**Expected Output:**

1. Drink water regularly throughout the day.
2. Take short breaks between study sessions.
3. Maintain a consistent sleep routine.
4. Include light physical activity in the daily routine.
5. Avoid unnecessary screen usage during breaks.
6. Maintain a balanced daily routine.
7. Keep the study environment organized.
8. Make time for relaxation and personal interests.

**Observation:**

The assistant provides general wellness suggestions that can be included in the user's daily routine.

### Module 7: Academic and General Query Assistant

**Prompt:**

"Act as an academic support assistant. Explain difficult technical concepts using simple English. Include definitions, important points and examples wherever necessary."

**Expected Output:**

The assistant can generate:

- Simple explanations of technical concepts.
- Important examination points.
- Short summaries of lengthy topics.
- Examples for better understanding.
- Comparisons between related concepts.
- Step-by-step explanations for academic questions.

**Observation:**

This module helps students understand unfamiliar subjects and organize their learning materials more effectively.

### Module 8: Assignment and Examination Planner

**Prompt:**

"Help me prepare an academic work plan. I have two assignments, one upcoming examination and a presentation to prepare. Arrange these activities according to urgency and suggest a suitable order of completion."

**Expected Output:**

| Activity | Suggested Order | Reason |
|---|---|---|
| Assignment 1 | First | Nearest deadline |
| Examination preparation | Second | Requires regular revision |
| Assignment 2 | Third | Needs sufficient completion time |
| Presentation preparation | Fourth | Can be divided into smaller tasks |

**Observation:**

The assistant prepares an academic work plan by considering the activities and requirements supplied by the user.

### Module 9: Feedback-Based Schedule Modification

**Prompt:**

"The previous timetable contains too many activities in the evening. Modify the schedule by reducing the workload, adding sufficient breaks and keeping the most important academic tasks."

**Expected Output:**

The assistant modifies the earlier schedule by:

- Reducing the number of activities in one session.
- Giving more time to important assignments.
- Including suitable breaks.
- Moving less urgent tasks to another available period.
- Maintaining a balance between academic and personal activities.

**Observation:**

This module demonstrates iterative prompting. The user provides feedback, and the language model generates an improved response using the updated instructions.

### Module 10: Personalized Preference-Based Assistant

**Prompt:**

"Prepare a productivity plan using these preferences: I prefer studying in the evening, I need short breaks after study sessions and I want to complete important assignments before other activities. Use these preferences while generating the schedule."

**Expected Output:**

The assistant prepares a schedule that:

- Places major study activities in the evening.
- Includes short breaks between sessions.
- Gives priority to important assignments.
- Keeps flexible activities for available time.
- Presents the schedule in an easy-to-follow format.

**Observation:**

This module demonstrates contextual personalization. The assistant uses preferences supplied in the conversation to make its suggestions more relevant. Persistent adaptation requires an implemented memory feature or an available memory setting.

### Module 11: Daily Progress Summary

**Prompt:**

"Prepare a daily progress report using these details: I completed my programming assignment and mathematics revision, but my presentation slides and laboratory record are still pending. Display completed and pending activities separately."

**Expected Output:**

**Completed Activities**
- Programming assignment.
- Mathematics revision.

**Pending Activities**
- Presentation slides.
- Laboratory record.

**Progress Summary**

The completed activities can be marked as finished, while pending tasks can be carried forward into the next schedule.

**Observation:**

The assistant provides a clear summary of completed and pending work. This helps the user review daily progress and plan the next day's activities.

### Module 12: Complete Personal Productivity Assistant

**Prompt:**

"Act as an intelligent personal productivity assistant. Combine daily task management, priority identification, study scheduling, reminder organization, wellness suggestions, academic support and progress tracking. Understand my instructions, present the response in organized sections and modify the plan whenever I provide new information."

**Expected Output:**

**Personal Productivity Summary**

1. **Task Management:** Displays the activities that need to be completed.
2. **Priority Identification:** Highlights urgent and important tasks.
3. **Daily Scheduling:** Creates a practical timetable.
4. **Reminder Organization:** Lists upcoming activities and deadlines.
5. **Wellness Guidance:** Provides simple daily wellness suggestions.
6. **Academic Support:** Helps with study-related questions.
7. **Progress Tracking:** Displays completed and pending tasks.
8. **Feedback Handling:** Modifies the plan based on updated instructions.

**Observation:**

The complete assistant combines the individual modules into a single application concept. It demonstrates how multiple prompts can work together to handle different everyday productivity requirements.

## 8. Sample User Interaction

The following example demonstrates how a user can interact with the productivity assistant through natural language.

**User:** I have an assignment, a mathematics test and a presentation to prepare. Help me organize my work.

**Assistant:** I can help you arrange these activities. First, I will identify the important tasks and prepare a suggested schedule.

**User:** My mathematics test is approaching, and the assignment must be submitted tomorrow.

**Assistant:** Based on the deadlines you provided, the assignment should be completed first, followed by mathematics revision. Presentation preparation can be scheduled after these urgent activities.

**User:** I do not want a continuous study schedule. Include breaks.

**Assistant:** Certainly. I will divide the activities into shorter sessions and include suitable breaks.

**User:** Give me a summary at the end.

**Assistant:** Your plan includes assignment completion, mathematics revision, presentation preparation and a final progress review.

**Observation:**

This interaction demonstrates natural language understanding, contextual prompting, task prioritization and feedback-based response modification.

## 9. Input–Process–Output (IPO) Model

The assistant follows an input-processing-output model to generate suitable responses.

**Input:**
- User instructions.
- Daily activity details.
- Task deadlines.
- Available time.
- Personal preferences.
- Feedback about previous responses.

**Process:**
- Interpret the user's instructions.
- Identify the requested productivity task.
- Extract relevant details.
- Prepare a suitable prompt.
- Generate a response using the LLM.
- Organize the output according to the requested format.
- Modify the response when new feedback is provided.

**Output:**
- Organized task lists.
- Priority-based activities.
- Daily and weekly schedules.
- Reminder summaries.
- Wellness suggestions.
- Academic explanations.
- Completed and pending task reports.

## 10. Progression of Prompt Designs

The experiment demonstrates how prompts can be improved step by step to obtain more useful and organized responses.

| Stage | Prompt Design | Expected Improvement |
|---|---|---|
| Stage 1 | Simple instruction | Generates a basic response |
| Stage 2 | Role-based instruction | Assigns a specific identity to the assistant |
| Stage 3 | Context-based instruction | Produces relevant suggestions |
| Stage 4 | Detailed instruction | Improves response completeness |
| Stage 5 | Structured output instruction | Organizes information into tables and lists |
| Stage 6 | Feedback-based instruction | Modifies previous responses |
| Stage 7 | Combined instruction | Handles multiple tasks through one assistant |

### Comparison of Simple and Advanced Prompts

| Simple Prompt | Advanced Prompt |
|---|---|
| Make a timetable. | Prepare a timetable based on my available time, academic deadlines and preferred study hours. |
| List my tasks. | Arrange my tasks according to urgency and importance and provide reasons for the priority. |
| Give wellness tips. | Suggest practical wellness habits for a student who spends several hours studying. |
| Help me study. | Prepare a study plan with revision sessions, practice questions and short breaks. |
| Change my schedule. | Modify the previous schedule based on my feedback while keeping urgent activities unchanged. |

**Observation:**

Simple prompts generally produce broad responses, whereas advanced prompts provide more context and specific instructions. Therefore, advanced prompt designs can generate outputs that are more relevant to the user's requirements.

## 11. Prompt Engineering Techniques Used

### 1. Zero-Shot Prompting

Zero-shot prompting provides a direct instruction without supplying examples. The LLM generates a response based on the given task.

**Application:** Creating a basic daily task list.

**Example:** "List five important activities for a college student."

### 2. Persona Pattern

The prompt assigns a specific role to the language model so that it responds according to that responsibility.

**Application:** Making ChatGPT act as a personal productivity assistant.

**Example:** "Act as an experienced academic planning assistant."

### 3. Contextual Prompting

Additional information about the user's routine, preferences and requirements is included in the prompt.

**Application:** Creating a timetable based on available study hours.

**Example:** "I am available after 5 PM and prefer studying in the evening. Prepare a suitable schedule."

### 4. Instruction-Based Prompting

The prompt provides clear directions about what the assistant should perform.

**Application:** Organizing activities according to their importance.

**Example:** "Separate my activities into high, medium and low priority."

### 5. Structured Output Prompting

The prompt specifies the format in which the generated information should be presented.

**Application:** Displaying tasks in tables and numbered lists.

**Example:** "Present the daily timetable using a table with time and activity columns."

### 6. Iterative Prompting

The user provides additional instructions to improve an earlier response.

**Application:** Modifying a timetable after receiving feedback.

**Example:** "Reduce the number of evening activities and include additional breaks."

### 7. Combined Prompting

Multiple instructions are included in a single prompt to perform related tasks.

**Application:** Combining task management, scheduling and wellness guidance.

**Example:** "Prepare a daily plan containing task priorities, study sessions and wellness suggestions."

### 8. Few-Shot Prompting

The prompt provides a small number of examples to guide the model's response format or pattern.

**Application:** Teaching the assistant how to organize task information consistently.

**Example:**

"Example: Submit assignment – High priority. Organize notes – Low priority. Now classify my remaining activities using the same format."

## 12. Evaluation of the Application

The application can be evaluated using the following criteria:

| Evaluation Criteria | Description |
|---|---|
| Response Accuracy | Checks whether the response matches the user's instructions |
| Relevance | Measures whether the suggestions relate to the requested task |
| Clarity | Checks whether the output is easy to understand |
| Organization | Evaluates the presentation of tasks and schedules |
| Flexibility | Checks whether the assistant can modify responses |
| Personalization | Evaluates the use of supplied preferences |
| Completeness | Checks whether all requested activities are included |
| Consistency | Checks whether repeated instructions produce a suitable format |
| User Interaction | Evaluates how effectively the assistant handles follow-up instructions |

## 13. Testing and Observations

The following test cases can be used to examine the assistant's expected behaviour.

| Test Case | Input | Expected Behaviour |
|---|---|---|
| TC01 | Enter a list of daily activities | Generates an organized task list |
| TC02 | Provide different deadlines | Arranges tasks by urgency |
| TC03 | Request a study timetable | Generates a structured schedule |
| TC04 | Provide reminder details | Displays upcoming activities |
| TC05 | Request wellness suggestions | Generates relevant general tips |
| TC06 | Ask an academic question | Provides a simple explanation |
| TC07 | Give feedback on a timetable | Modifies the earlier schedule |
| TC08 | Provide personal preferences | Generates a context-based plan |
| TC09 | Report completed tasks | Separates completed and pending activities |
| TC10 | Combine multiple requirements | Generates a complete productivity plan |

### Observations

1. The assistant can understand different types of natural language instructions.
2. Clear prompts help generate more relevant responses.
3. Contextual information improves the usefulness of generated schedules.
4. Structured prompts make the output easier to read.
5. Feedback can be used to modify previous responses.
6. Separate modules make the application easier to organize.
7. Combining related prompts creates a more complete productivity assistant.
8. Actual reminder notifications and persistent data storage require additional application integration.

*These are expected observations based on the designed prompts and test cases. Actual execution results should be recorded after testing the application.*

## 14. Advantages

1. Helps users organize daily activities in one place.
2. Reduces the effort required to prepare task lists manually.
3. Improves time-management and planning skills.
4. Helps identify urgent activities and approaching deadlines.
5. Generates flexible study schedules based on user requirements.
6. Provides quick responses to general academic questions.
7. Encourages better organization of assignments and examination preparation.
8. Supports natural language interaction instead of complicated commands.
9. Allows users to improve responses through additional instructions.
10. Demonstrates the practical use of generative AI in everyday activities.
11. Helps users understand different prompt engineering methods.
12. Can be extended with calendar integration and task tracking.
13. Supports multiple productivity functions through one assistant.
14. Reduces the need to manually organize information in separate formats.

## 15. Limitations

1. The quality of responses depends on the clarity of the prompts.
2. Incorrect or incomplete user information may produce unsuitable suggestions.
3. Generated schedules may need manual verification and modification.
4. The LLM may misunderstand instructions containing multiple requirements.
5. Actual notifications require integration with a reminder or scheduling service.
6. Persistent preference adaptation requires a suitable memory mechanism.
7. AI-generated information should be reviewed before important decisions.
8. The application depends on the availability of the AI service and internet connection.
9. The assistant cannot independently verify task completion unless the user provides updates or a tracking system is connected.
10. Personal information should be shared carefully while interacting with AI tools.
11. Generated responses may vary when the same prompt is entered multiple times.
12. Calendar conflicts cannot be reliably identified without access to the user's actual calendar information.

## 16. Future Enhancements

1. Integrate a digital calendar to manage academic and personal events.
2. Add a task-completion tracking feature.
3. Introduce voice-based interaction for easier communication.
4. Connect the application with a reminder service for actual notifications.
5. Develop a graphical user interface for better accessibility.
6. Add weekly productivity reports and progress summaries.
7. Implement preference storage to support personalized responses.
8. Include multilingual support for users who prefer different languages.
9. Add automatic timetable modification when the user updates their availability.
10. Provide export options for saving schedules and task lists.
11. Integrate a database to store task information.
12. Add a dashboard to display pending and completed activities.
13. Provide calendar-based task visualization.
14. Introduce personalized academic planning features.

## 17. Applications

The personal productivity assistant can be used in several areas:

**Education**
- Organizing assignments and laboratory records.
- Preparing examination schedules.
- Managing project deadlines.
- Creating revision plans.

**Personal Planning**
- Organizing everyday activities.
- Preparing shopping and activity lists.
- Planning personal events.
- Reviewing daily responsibilities.

**Work Management**
- Organizing meeting schedules.
- Preparing task summaries.
- Prioritizing work activities.
- Managing project-related responsibilities.

**General Information Assistance**
- Answering common questions.
- Explaining unfamiliar concepts.
- Preparing summaries.
- Generating ideas and suggestions.

## 18. Conclusion

The experiment demonstrates how different prompt engineering methods can be combined to develop a useful personal productivity assistant. By dividing the application into task management, scheduling, wellness guidance and general query handling, the system provides organized responses for everyday requirements. It also highlights how user feedback can be used to improve the quality and relevance of AI-generated suggestions.

## Result

The lab exercise resulted in the creation of a prototype concept for a personal assistant powered by large language models. Students were able to:  Understand how to tailor LLM prompts to real-life applications.  Foster creativity by designing features suited to their personal or academic lives.  Learn prompt engineering techniques for optimal interaction with AI tools.  Experience the versatility and utility of generative AI in solving everyday problems.
