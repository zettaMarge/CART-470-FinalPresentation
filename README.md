# Falls / Chutes

This project is a website publication of VK Preston work Falls / Chutes, a large-scale digital installation exploring grief, caregiving, and the COVID-19 long-term care crisis through the landscape of Ottawa’s Rideau Falls through the seasons. It features a mix of photography, videos, musical compositions and poetry created by VK Preston and their team of artistic collaborators.

- Website link: https://ifand.ca/fallschutes 
- Seasons editor link: https://ifand.ca/fallschutes/editor 
- Landing page editor link: https://ifand.ca/fallschutes/landing-editor


## Features
The Falls / Chutes website project is split into three sections: the general public experience, the seasons editor, and the landing page editor.

---
### General Public Experience
This part of the website was created using the React library, with Node.js as the framework. Both of these are free, open-source tools for well-structured and reusable web development.

When visiting the website, users are able to tab through either information of the If& collective - a group of artists with whom VK Preston is affiliated and collaborating with - or things related to the Falls / Chutes project itself. Among others, users can see:
- anything on the project’s partners;
- any upcoming presentation of the project itself;
- information pertaining to presenters;
- and contact information.

Users are also able to select any available season, which will let them view and experience a selected arrangement of pictures, videos, texts, and audio tracks from the project, through the lens of that specific season.

---
### Seasons Editor
This was made using Bootstrap as our design system because of its straightforward, out-of-the-box UI creation. It allows a user to easily change the contents and layouts of specific seasons through simple buttons, dropdowns, and textboxes. 
The main features of this editor are:
- <b>Preview draft:</b>
  - Shows how the website will look once the changes are published.
- <b>Save draft:</b>
  - Saves the changes made to the website and stores them privately on the server, without making it publicly viewable yet.
- <b>Publish:</b>
  - Applies the current draft to the public end of the website, updating what is currently being displayed.
- <b>Undo and Redo:</b>
  - There is a history stack implemented within the editor which allows for redoing and undoing at any point within the editing process if there is a mistake.
- <b>Season selection:</b>
  - A dropdown menu that changes which section of the Falls / Chutes publication is being edited.
- <b>Season Overview:</b>
  - Displays a minimized version of the currently selected season and can be scrolled through;
  - Seasons are split into sections, which can be rearranged by dragging & dropping them over one another;
  - Each section can be edited individually by clicking on them.
- <b>Audio Selection:</b>
  - An audio file can be uploaded and selected to play across the current season when published.
- <b>Add section:</b>
  - Allows for more sections to be added to the season.

When a specific section is selection, it can be edited using the following features:
- <b>Title:</b>
  - Names the section for easier separation. This is not displayed in the general public experience..
- <b>Width in screens:</b>
  - Changes how long the section is before the next one starts.
- <b>Background color:</b>
  - Allows the user to select a colour for the background with a colour picker.
- <b>Background image:</b>
  - Allows the user to select an image stored on the server as the background, either by selecting one or by typing the path to its source;
  - Overrides the background color attribute;
  - Images can be uploaded to the server from the user’s local computer.
- <b>Blend mode:</b>
  - Changes the harshness of the gradient on the background color.
- <b>+ image:</b>
  - Allows the user to select an image stored on the server to be displayed in the section, either by selecting one or by typing the path to its source;
  - Images can be uploaded to the server from the user’s local computer;
  - The user can also edit its alt text, change its position and size, and add special effects to it:
    - Parallax: slightly displaces the image’s contents based on how far along the user scrolls by;
    - Mouse Hover: image tilts slightly when the mouse cursor hovers over it;
    - Position Offset: image’s position updates slightly, following the mouse cursor;
    - Scroll Gradient Blend: image gradually appears and disappears based on how far along the user scrolls by.
- <b>+ video:</b>
  - Allows the user to select a video stored on the server to be displayed in the section ;
  - The user can also change its position and size.
  - Videos can be uploaded to the server from the user’s local computer.
- <b>+ text:</b>
  - Allows the user to write in text segments;
  - Users can also edit the text’s color, position, and size.
- <b>+ media group:</b>
	- Allows the user to place images, videos, or texts over one another and change their order;
	- Each media type behaves in the same way as its individual counterpart mentioned previously.
- <b>Delete section:</b>
  - Deletes the section and all its content completely from the draft.

---
### Landing Page Editor
This was also made using Bootstrap as our design system. It allows for content on the landing page to be completely edited, such that sections only appear on the landing page once both a title and a paragraph have been provided in the editor. This prevents empty areas from creating awkward gaps in the layout.
The main features of this editor are:
- <b>Save changes:</b>
    - Saves the changes and immediately publishes the changes to the public landing page.
- <b>Editing Language:</b>
    - The website supports English, French, and Spanish as its display language and can easily be switched;
    - The text can be edited for each language individually.
- <b>Rich text editing:</b>
    - All descriptive textboxes can be selected and formatted to be bold, italicized, or underlined;
    - Lists can be formed either with bullet points or with numbers;
    - The formatting of the text appears in both the editor of the landing page, and the public landing page.

For the section about the Falls / Chutes project:
- <b>Page Introduction:</b>
    - Adds a title and an introductory paragraph.
- <b>Partners:</b>
    - Adds a heading and a partner’s introductory text.
- <b>Upcoming Events:</b>
    - Adds a section heading and an introduction for upcoming events;
    - + Add event:
        - Allows the user to add a title, date, description, and/or URL to create an event;
        - The event can be deleted with the “Remove” button.
    - The user can add a closing paragraph to the event section.
- <b>For Presenters:</b>
    - Adds a heading, as well as the presenter's text.
    - The user can also add any additional information;
    - The user can specify a technical rider URL or text link for the artist's document of their technical requirements;
    - The user can add the presenter’s contact information with a heading, a description, and an email.

For the section about the IF& collective:
- <b>IF& Collective:</b>
    - Adds a heading and the collective description.
- <b>The Artists:</b>
    - Adds a heading and artists’ description.
- <b>Website Development:</b>
    - Adds a heading and the website development credits.

Regardless of which section is displayed:
- <b>Footer:</b>
    - Adds a footer section to the page.
- <b>Season Images:</b>
    - The user can choose an image to display for each season individually on the landing page from the available media on the server;
    - New images can be uploaded to the server from the user’s local computer;
    - The images can be previewed or not by a checkbox.
    - Alt text can be added for each image to indicate which season the image is for (the alt text must be edited separately for each language of the landing page).
