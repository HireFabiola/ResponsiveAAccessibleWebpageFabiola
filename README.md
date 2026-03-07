Accessible Design Co. – Responsive Webpage
Project Overview

This project is a responsive, multi-section webpage designed for a fictitious company called Accessible Design Co. The goal of the project is to demonstrate best practices in semantic HTML, responsive design, and web accessibility.

The webpage includes a structured layout using semantic HTML elements, responsive design implemented with Flexbox and CSS Grid, and accessibility features such as ARIA attributes, meaningful alt text, and keyboard navigation support.

The site is designed to function across different screen sizes and browsers while remaining accessible to users who rely on assistive technologies.

Features
Semantic HTML Structure
The webpage uses meaningful HTML5 elements to create a clear and organized layout:
<header>
<nav>
<main>
<section>
<article>
<footer>
Headings (<h1>, <h2>, <h3>) are used to create a logical content hierarchy that improves readability and accessibility.

Responsive Design
The layout adapts to different screen sizes using Flexbox, CSS Grid, and media queries.
Responsive features include:
A Flexbox-based navigation bar that adjusts on smaller screens
A CSS Grid layout used in the services section
Media queries with breakpoints at:
600px (mobile devices)
1024px (tablet and desktop screens)
The grid layout collapses into a single-column layout on smaller screens for improved mobile usability.

Accessibility Features
Accessibility was an important focus of this project. The webpage includes:
ARIA roles and attributes:
role="navigation" for the navigation bar
aria-label where additional context is needed
Meaningful alt text for images
Decorative images using alt=""
Accessible form design:
<label> elements associated with each form input
aria-describedby used for instructions and feedback
Keyboard-friendly navigation
Visible focus states for links and buttons
These features help ensure the website is usable for individuals using screen readers or keyboard navigation.

Page Sections
Header
Company logo (placeholder image)
Navigation menu with links:
Home
About Us
Services
Contact

Hero Section
Large background image
Headline welcoming users
Call-to-action button

About Us
Description of the company
Mission and purpose of Accessible Design Co.

Services
Grid-based layout displaying company services
Each service includes an icon/image and a short description

Contact Form
Users can submit inquiries using the following fields:
Name
Email
Subject
Message
The form includes accessible labels and ARIA attributes to support assistive technologies.

Footer
Copyright information
Social media links
Contact details

Technologies Used
HTML5
CSS3
Flexbox
CSS Grid
Media Queries
ARIA Accessibility Attributes

How to View the Project
View Locally
Clone the repository:
git clone https://github.com/HireFabiola/ResponsiveAAccessibleWebpageFabiola.git
Open the project folder and launch:
index.html
in your preferred web browser.

Project Goals
This project was created to practice:
Building semantic HTML webpage structures
Implementing responsive layouts
Applying accessible design principles
Using Flexbox and CSS Grid for layout design

Reflection
What accessibility challenges did you face, and how did you address them?

One of the main challenges I faced was verifying the true functionality of the accessibility features. Because I do not currently have access to assistive technologies such as screen readers or other accessibility tools, I was not able to fully test how the site behaves in real assistive environments.

As a result, much of the accessibility implementation—such as ARIA roles, labels, and semantic HTML—was completed based on best practices and theoretical understanding. In a real-world development environment, I would strongly recommend testing the website using actual assistive technologies and accessibility auditing tools before finalizing the implementation.

How did you ensure that your design was responsive and accessible to all users?

To test responsiveness, I manually resized the browser window to simulate different device screen sizes. This allowed me to verify that the layout adapted properly across breakpoints and that the navigation, grid layout, and content sections adjusted appropriately on smaller screens.

For accessibility, I incorporated semantic HTML elements, meaningful alt text for images, and ARIA attributes where appropriate. These practices help improve the overall usability of the site for users who rely on assistive technologies.

What tools or resources did you find most helpful during this project?

As a visual learner, I found several short YouTube tutorials extremely helpful in understanding the concepts behind Flexbox and CSS Grid. These resources helped me visualize how layouts behave and how elements can be positioned within containers.

Through this project, I feel that my understanding of Flexbox and Grid has become much more solid. While I know I have only begun to explore the many features and properties available, my confidence in using these layout systems has increased significantly as a result of completing this project.

Project Structure
This section shows how your files are organized in the repository.
Project Structure

ResponsiveAAccessibleWebpageFabiola/
│
├── index.html
├── About_Us.html
├── Services.html
├── Contact_Us.html
├── styles.css
├── ReadMe.md
│
└── images/
    ├── 14-Ways-To-Make-Learning-Technology-More-Accessible-ill_WCAG-Platform-1.png
    ├── About Us 6.jpg
    ├── About_Us_page.jpg
    ├── AdobeStock_1806087658_Editorial_Use_Only.png
    ├── Audit Services.jpg
    ├── Contact_Us_Page.jpg
    ├── Contact_UsClear.png
    ├── logo.png
    ├── optimization.jpg
    └── Our_Services.jpeg

    Author

Fabiola Aurelien