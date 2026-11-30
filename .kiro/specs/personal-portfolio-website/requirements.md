# Requirements Document

## Introduction

A single-page personal portfolio website built with pure HTML, CSS, and JavaScript (no frameworks or build tools). The site presents the owner's identity, skills, projects, and contact information in a clean, responsive layout that loads fast on all devices and screen sizes.

## Glossary

- **Website**: The single HTML file and its associated CSS and JS that constitute the portfolio.
- **Visitor**: A person viewing the portfolio in a web browser.
- **Owner**: The individual whose portfolio is being presented.
- **Section**: A distinct content area within the single page (Hero, About, Skills, Projects, Contact).
- **Navbar**: The fixed navigation bar at the top of the page containing links to each Section.
- **Hero**: The first visible Section containing the Owner's name, tagline, and a call-to-action button.
- **Project_Card**: A styled UI element displaying one project's title, description, and links.
- **Contact_Form**: The HTML form through which a Visitor submits a message to the Owner.
- **Smooth_Scroll**: Browser-native CSS scroll behavior that animates page jumps between Sections.
- **Responsive_Layout**: A layout that adapts its structure and element sizes to the Visitor's viewport width.
- **Hamburger_Menu**: A toggle button that reveals or hides the navigation links on small viewports.

---

## Requirements

### Requirement 1: Single-Page Structure

**User Story:** As a Visitor, I want all content on one page, so that I can browse the portfolio without page reloads.

#### Acceptance Criteria

1. THE Website SHALL be delivered as a single `index.html` file that contains all markup, with styles in an external `style.css` and scripts in an external `script.js`.
2. THE Website SHALL contain exactly the following Sections in order: Hero, About, Skills, Projects, and Contact.
3. WHEN a Visitor loads the Website, THE Website SHALL display all Sections on a single scrollable page without redirects or navigation to separate pages.

---

### Requirement 2: Navigation Bar

**User Story:** As a Visitor, I want a navigation bar with links to each section, so that I can jump directly to any part of the page.

#### Acceptance Criteria

1. THE Navbar SHALL be fixed to the top of the viewport and remain visible while the Visitor scrolls.
2. THE Navbar SHALL contain one anchor link per Section, labelled with the Section name.
3. WHEN a Visitor clicks a Navbar link, THE Website SHALL use Smooth_Scroll to bring the target Section into view.
4. WHILE the Visitor's viewport width is below 768 px, THE Navbar SHALL hide the anchor links and display the Hamburger_Menu button instead.
5. WHEN a Visitor clicks the Hamburger_Menu button, THE Navbar SHALL toggle the visibility of the anchor links as a vertical dropdown.

---

### Requirement 3: Hero Section

**User Story:** As a Visitor, I want to immediately see who the Owner is and what they do, so that I can decide quickly whether to explore the portfolio further.

#### Acceptance Criteria

1. THE Hero Section SHALL display the Owner's full name as a primary heading (h1).
2. THE Hero Section SHALL display a short tagline or job title as a secondary heading (h2 or p).
3. THE Hero Section SHALL display a call-to-action button that, when clicked, scrolls to the Projects Section using Smooth_Scroll.
4. WHILE the Visitor's viewport width is below 768 px, THE Hero Section SHALL stack its content in a single column with text centered.

---

### Requirement 4: About Section

**User Story:** As a Visitor, I want to read a brief biography of the Owner, so that I can understand their background and experience.

#### Acceptance Criteria

1. THE About Section SHALL display a profile image of the Owner.
2. THE About Section SHALL display a short biography paragraph of no fewer than 30 words.
3. WHILE the Visitor's viewport width is 768 px or above, THE About Section SHALL display the profile image and biography side by side in two columns.
4. WHILE the Visitor's viewport width is below 768 px, THE About Section SHALL stack the profile image above the biography in a single column.

---

### Requirement 5: Skills Section

**User Story:** As a Visitor, I want to see the Owner's technical skills, so that I can evaluate their capabilities at a glance.

#### Acceptance Criteria

1. THE Skills Section SHALL display each skill as a labeled badge or card element.
2. THE Skills Section SHALL display at least six distinct skill items.
3. THE Skills Section SHALL arrange skill items in a wrapping grid so that items flow to the next row when horizontal space is exhausted.
4. WHILE the Visitor's viewport width is below 480 px, THE Skills Section SHALL display skill items in a single-column layout.

---

### Requirement 6: Projects Section

**User Story:** As a Visitor, I want to see the Owner's past projects, so that I can assess the quality and variety of their work.

#### Acceptance Criteria

1. THE Projects Section SHALL display at least three Project_Cards.
2. EACH Project_Card SHALL display the project title, a short description, and at least one link (either a live demo URL or a source-code repository URL).
3. WHILE the Visitor's viewport width is 768 px or above, THE Projects Section SHALL display Project_Cards in a grid of at least two columns.
4. WHILE the Visitor's viewport width is below 768 px, THE Projects Section SHALL display Project_Cards in a single-column layout.
5. WHEN a Visitor clicks a link inside a Project_Card, THE Website SHALL open the link in a new browser tab.

---

### Requirement 7: Contact Section

**User Story:** As a Visitor, I want to send a message to the Owner directly from the page, so that I can initiate contact without leaving the site.

#### Acceptance Criteria

1. THE Contact Section SHALL display a Contact_Form with the following fields: Name (text), Email (email), and Message (textarea).
2. THE Contact_Form SHALL mark all three fields as required.
3. WHEN a Visitor submits the Contact_Form with all fields filled and a valid email address format, THE Contact_Form SHALL display a visible success message confirming the submission.
4. IF a Visitor submits the Contact_Form with any required field empty, THEN THE Contact_Form SHALL display an inline validation error indicating which field is missing.
5. IF a Visitor submits the Contact_Form with an invalid email address format, THEN THE Contact_Form SHALL display an inline validation error on the Email field.

---

### Requirement 8: Responsive Layout

**User Story:** As a Visitor using any device, I want the layout to adapt to my screen size, so that the site is readable and usable without horizontal scrolling.

#### Acceptance Criteria

1. THE Website SHALL use a CSS viewport meta tag to control layout scaling on mobile devices.
2. THE Responsive_Layout SHALL use CSS media queries or CSS Grid/Flexbox fluid rules to reflow content at breakpoints of 480 px and 768 px.
3. WHILE the Visitor's viewport width is below 480 px, THE Website SHALL not require horizontal scrolling to view any content.
4. THE Website SHALL not use any external CSS framework (such as Bootstrap or Tailwind) or JavaScript framework (such as React or Vue).

---

### Requirement 9: Performance and Accessibility

**User Story:** As a Visitor on a slow connection, I want the page to load quickly, so that I am not waiting for the content to appear.

#### Acceptance Criteria

1. THE Website SHALL load all required assets (HTML, CSS, JS, one profile image) with a total uncompressed size below 500 KB.
2. THE Website SHALL use semantic HTML5 elements (`header`, `nav`, `main`, `section`, `footer`, `article`) to structure each content area.
3. THE Website SHALL provide a non-empty `alt` attribute for every `img` element.
4. THE Website SHALL achieve a Lighthouse Performance score of 90 or above when tested on a localhost server.
5. THE Navbar SHALL provide a visible keyboard-focus style on each interactive element so that keyboard-only Visitors can identify the focused element.
