# CS719 Assignment - Web Technologies Explorer

## Assignment overview:

In this assignment, you will create a **single-page application (SPA)** that helps users explore and learn about the top 20 web technologies.

This handout contains the requirements for the assignment. For extra information relating to the weighting and due date, see details in Canvas.

You will use the provided array of objects relating to web technologies as your data source, and you will design a responsive, user-friendly web page with multiple interactive components.

The application should include:

* A **sidebar** listing all technologies by name
* A **filter and sort eplorer panel** to explore the technologies
* A **detailed view component** to show full information on a selected technology
* An **HTML form** to allow users to add new technologies with full validation
* A **header and footer**

You should use separate Svelte components for each major part of the page.

Your site must be **responsive** and work well on both wide and narrow screens (e.g., phones).

## Instructions

For this assignment you have been provided with:

- The basic Svelte project template
- A JavaScript file `web-technologies.js` that contains the array of JavaScript objects
- You have been provided with the initial `+page.svelte` and you will need to create new components to link to this page

For this assignment you are required to make make a series of components to implement specific functionality related to displaying and interacting with data from the `web-technologies.js` file.

This assignment does not give you exact specifications for the layout or style; you must make decisions relating to page layout and design style. However, you are required to meet certain requirements which are listed in these instructions.

You can choose exactly where on the page components are positioned; however, aim to make the layout intuitive for users and consider how similar features have been implemented in other websites. 

You should also choose which HTML elements and CSS properties you want to use within the components you create. You can choose how you want to balance global CSS and component level CSS.

There are no screenshots in this handout as you should read the requirements carefully and then come up with your own design for the layout and style.

Requirements for layout and style:

* The page should have good usability; you should review Nielsen's 10 Usability Heuristics
* The page should be fairly intuitive to use and where possible use established conventions for interactive elements like sorting, filtering and forms
* The page should be responsive, display well and be usable on narrower screens (e.g. phones)
* The page should have a distinctive non-minimalist design style that uses a colour palette of your choice
* The page should follow conventions for good accessibility; you should research how to make pages accessible for visually impaired users who may be relying on assistive technologies like screen readers

It is suggested that you read the requirements carefully and plan your layout to think through where you want to position components on the page and what you want the page to look like on wide and narrow screents.

You may wish to use a tool like Figma to plan the layout of your page.

The requirements in this handout are a goal to aim for; you should consider how to best prototype the basic features and layout in an order that works for you. You do not need to complete components in the order listed below, so consider carefully how you approach the task. You may wish to leave more complex logic like filtering and form validation until later and focus on getting all major components and styling within the layout first.

## Requirements for each component:

### Detailed view component

There should be a detailed view component which displays all information relating to one specific currently selected technology. This should include the features which should be displayed in a way that makes the individual features clearly visible; for example, you could display each feature as a bullet point in the list. All other properties of the selected technology should

When the user clicks on a technology from the sidebar or the filter and sort panel, whichever technology was clicked on should be displayed in the detailed view.

When the page first loads or is refreshed, there should be a random selected technology to display in the detailed view. Implement this so that a random one of the technologies is selected out of the 20 possible technologies.

### Sidebar component

There should be a sidebar somewhere on the page which displays the names of all technologies.

When the user clicks on a technology in the sidebar, the detailed view should update to display that technology.

### Filter and sort explorer component

There should be a filter and sort explorer component that allows the user to filter and sort technologies based on several properties. Users should be able to apply a filter and sort together; for example, show all technologies within a range of years and sort alphabetically.

The explorer panel should show details about all technologies that are currently selected with the filter; if a user is using just sort without a filter, all technologies should appear within the component.

The component should show at minimum the name, users, year created and enterprise adoption for all technologies that are currently being viewed.

The user should be able to filter based on:

* The year created by entering a upper and lower range to view all technologies created within those years
* Enterprise adoption to view technologies for which it is either true or false that they have been adopted by large enterprises

The user should be able to sort based on:

* Year created ascending or descending
* Users ascending or descending
* Name ascending or descending

### HTML technology input form

This component should have a form that lets users input a new technology that will be added to the list of technologies.

The form should allow users to input all information required to enter a complete new object into the array of technologies objects except the ID.

The ID for a newly entered technology should be automatically generated when it is added to the array.

The form should validate data so that it is not possible to submit the form with invalid information. You will need to research how to validate inputs in forms within Svelte.

You will also need to research how to add the data from the form to the array of technologies objects.

The requirements for validation should be:

* `name` cannot be empty and must be 2 or more characters
* `type` cannot be empty and must be 2 or more characters
* `description` cannot be empty and must be 30 or more characters
* `users` must be a number and cannot be negative
* `yearCreated` must be a number and between 1900 and 2050
* `enterpriseAdoption` must be a boolean value
* `features` - users should be able to enter multiple features which should be strings of 2 or more characters; they must enter at least 1 feature, but they should be able to enter up to 10 features

For all of the data above, make sure to choose appropriate HTML elements for the type of input. Often form validation can be implemented more easily by choosing and configuring appropriate input elements.

NOTE: This assignment is a prototype of a user interface that is not connected to a database, it is ok to just push the new technology to the array of technologies even though this will mean that the newly inputted data is lost when the page is refreshed

### Header and footer

The page should have header and footer components. You should add some basic content to these components.

At minimum the header should have a title and the footer should have information about who created the site.

You may wish to add more things like a logo to the header.

# Advanced requirements

These advanced requirements should be considered extension steps. They will gain some more marks if they are completed; however, there will not be a major deduction in marks if you do not have time to complete these advanced requirements.

#### Dark mode:

A user should be able to toggle dark mode on or off which should switch the site between a darker or lighter theme; you should choose the darker and lighter theme carefully to make sure that it still integrates your design style and colour palette.

#### Logo images for technologies:

You should find logo images for all of the technologies in the array of technologies objects. These logo images should be added to the `static` directory in your project and the file names of these images should be added as properties of the objects in the `web-technologies.js` file so that you can use the file name to display the logos in the page. These logo images should then be displayed within the detailed view component you created. Make sure to choose appropriately sized logos and position them appropriately in the browser so that they fit well with your layout and design style.

#### Search functionality:

You should add search functionality to your page somehow which allows the user to search for technologies. The search should at least search for words contained within the `title` and `description`; however, you may wish to add additional functionality to search other properties too. The search should search key words or phrases within any substring of the text; for example, searching for `flow` would match `workflows`. You can add search to your page within the filter and sort component. When there is a match for a search a user should be able to view all matching items within the filter and sort explorer component.
