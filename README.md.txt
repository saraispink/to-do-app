CS50 2024
Name: [sara salim al-balushi]
GitHub Username: [saraispink]
Video: [https://youtu.be/UaW9Pp446ME]

Overview
TaskList is a web application that allows users to manage daily tasks with an intuitive interface. The application enables users to add, complete, and delete tasks, with all data persisted locally in the browser. Built with HTML, CSS, and JavaScript, and using vs code as a code editor. This project demonstrates fundamental web development concepts while providing a practical tool for personal productivity.

Project Files
The project consists of three main files:

index.html - The main HTML structure

style.css - All styling and responsive design

app.js - JavaScript functionality and data management

Design and Implementation i used 
HTML Structure (index.html)
The HTML document follows a simple structure while incorporating modern web practices. The document begins with standard HTML declaration and includes essential meta tags for responsive design. The page features:

A visually distinctive heading styled with decorative Unicode characters

A form with an input field and submit button for adding new tasks

An unordered list container for displaying tasks

Two sample task items (for demonstration during development) that are replaced dynamically when the JavaScript loads

Custom SVG icons for checkboxes and delete buttons, that i used from https://fonts.google.com/
Key accessibility features include proper label associations with form elements and ARIA-compatible markup.

CSS Styling (style.css)
The CSS implements  visual design system:

Color Scheme: Using CSS custom properties, I created a consistent color palette:

--background: Soft pink (#ffcff7) for the page background

--primary-color: Vibrant pink (#f22d79) for task containers

--secondary-color: Bright yellow (#faec66) for accents

--accent-color: Calm blue (#5aacf4) for interactive elements

--text-color: Deep brown (#170101) for readability

Layout and Responsiveness:

The application uses Flexbox for centering content and arranging task elements

A media query adjusts the layout for screens under 500px wide, moving the "ADD" button below the input field and scaling typography appropriately

Task items feature rounded corners and subtle spacing for visual clarity

Interactive States:

Hover effects on delete buttons change the icon color

Checked tasks display with strikethrough text and altered colors

Focus states on input fields provide visual feedback without disrupting the design

JavaScript Implementation (app.js)
The JavaScript handles all application logic, and I received some guidance from my professors on several implementation details, particularly around localStorage usage and event delegation patterns.

Core Data Structure: Tasks are stored as objects in an array:

javascript
{
  txt: "Task description",
  completed: false
}
Key Functions:

addTodo(): Captures input from the form, validates it, creates a new task object, and updates both the display and localStorage.

updateTodoList(): Clears and rebuilds the task list in the DOM based on the current task array. This function ensures the visual display always matches the underlying data.

createTodoItem(): Dynamically generates HTML for each task, including event listeners for the checkbox (to mark completion) and delete button. This function was particularly challenging, and I worked with course staff to properly implement closure for maintaining correct task indices.

saveTodos() and getTodo(): Manage persistence using localStorage. These functions serialize and deserialize the task array using JSON methods.

deleteTodoItem(): Removes tasks from the array and updates both storage and display.

Event Handling: The application uses event listeners for:

Form submission (to add tasks)

Checkbox changes (to toggle completion status)

Delete button clicks (to remove tasks)

Challenges and Solutions
Data Persistence: Implementing localStorage required understanding JSON serialization. With guidance, I learned to properly stringify objects for storage and parse them when retrieving data.

Dynamic Element Creation: Generating task items with proper event binding was complex. The solution involved creating elements with template literals and attaching event listeners that reference the correct array index.

Responsive Design: Ensuring the interface worked on mobile devices required testing and adjusting CSS breakpoints. The media query at 500px provides an optimal mobile experience.

State Management: Keeping the task array, localStorage, and DOM synchronized was initially confusing. I implemented a unidirectional data flow where the task array is the single source of truth.

Usage
Open index.html in a modern web browser

Type a task in the input field and click "ADD" or press Enter

Click the circular checkbox to mark a task as complete (strikethrough visual feedback)

Click the trash can icon to delete a task permanently

Close and reopen the browser to see tasks persist

Distinctiveness and Complexity
While to-do applications are common learning projects, TaskList distinguishes itself through:

Custom Visual Design: The color scheme, typography, and iconography create a cohesive aesthetic that goes beyond minimal examples.

Complete Feature Set: Unlike basic implementations, TaskList includes persistent storage, task completion toggling, and deletion—all essential for a usable application.

Responsive Implementation: The application works seamlessly across desktop and mobile devices.

Accessibility Considerations: Proper label associations and keyboard navigation support inclusive use.

The project demonstrates complexity through its integration of multiple technologies, data persistence implementation, and responsive design—all while maintaining clean, readable code.

Testing
I tested the application across multiple scenarios:

Adding tasks with various lengths and characters (to make sure it will not crash)

Marking tasks as complete and incomplete

Deleting tasks from different positions in the list

Closing and reopening the browser to verify persistence

Using the application on different screen sizes

Testing keyboard navigation (Tab, Enter keys)

All core functionality works as intended.

Acknowledgments
I consulted the following resources during development:

CS50 Lectures and Shorts on JavaScript and Web Programming

MDN Web Docs for JavaScript and DOM API references

CSS-Tricks for Flexbox and responsive design technique

i got some assistance from my professors for debugging 

Special thanks to the CS50 teaching staff for their guidance on JavaScript implementation, particularly around localStorage usage and event handling patterns, which were challenging concepts for me as a beginner in the language.

Conclusion
TaskList represents my growing proficiency in web development through CS50. The project integrates HTML structure, CSS presentation, and JavaScript behavior into a functional application. Beyond meeting technical requirements, I focused on creating an aesthetically pleasing interface that provides a satisfying user experience. This project has solidified my understanding of client-side web development and prepared me for more advanced programming challenges.

