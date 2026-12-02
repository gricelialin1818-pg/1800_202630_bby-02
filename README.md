GoalGetter

## Overview

Theme: Older and Wiser

GoalGetter is a web based app aimed at helping youths complete academic goals. The team believes that getting older is not something we can choose but how we get older, how we move towards each goal, and how we improve is. 


Our early research found that younger people didn't necessarily have trouble setting goals or coming up with ways to do them. Instead, they faced difficulty remaining consistent. We sought a solution and found that goal completion significantly increased from two factors, reward and accountability. To reflect this, GoalGetter was designed with an Achieve-Reward-Share model. Goals are created in the main page, rewards and reminders are created in each goal's details, and a goal can be posted in the social page for the broader community to support.

---

## Features

- Create goals on the main page
- Edit goal details including name, description, steps, deadline, and reward
- Delete goals
- Check off goal steps as you complete them
- Convert a completed goal to stay within achievements page
- Post goals or create a brand new post from scratch
- Add post details including name, description, text, and privacy
- View personal posts
- Delete personal posts
- Like a post
- Comment on a post

---

## TECH STACK

- **Frontend**: Bootstrap, SweetAlert2, Cloudinary, HTML, JavaScript, CSS
- **Backend**: Firebase hosting
- **Database**: Firestore
- **Build Tools**: npm, Vite

---

## SETUP INSTRUCTIONS

1. **Clone** the repository
2. **Install dependencies** by running `npm install` in the project root directory
3. **Start the development server** by running the command: `npm run dev`
4. Open your browser and visit the local address shown in your terminal (usually `http://localhost:5173` or similar).

Once the application is running: 
1. Login or sign up
2. Go to main page (bottom left on nav) and create a goal (middle on nav)
3. Fill the details for a goal
4. Go back to main page, click details of goal, and check off on steps (a goal with all checks is sent to the achievements page accessible through the hamburger)
5. Click the trash icon on the goal. Cancel the deletion
6. Go to the social page (bottom right on nav) 
7. Post a goal. Choose whether to make a post based off your previously created goal or make one from scratch
8. Fill post details
9. Like your post
10. Comment on a post

---

## PROJECT STRUCTURE
```
1800_202630_bby-02/
├── dist/
     └── assets/
     └── images/
     └── index.html
├── fonts/
├── node_modules/
├── src/
     └── components/
     └── main.js
     └── social.js
     └── all the other js files
├── styles/
│   └── style.css
├── images/
├── main-goals-listed.html
├── social.html
├── package.json
├── README.md
├── vite.config.js
├── all the other html files

```
---

## CONTRIBUTORS

- **Keelie!** - BCIT CST Student with a passion for music, both playing and listening to it.

- **Gricelia Lin** - BCIT CST Student with a passion for outdoor adventures and user-friendly applications. Fun fact: I love listening to music and I have a pet tortoise!

- **Enrique(Eric) Dumlao** - BCIT CST student that enjoys reading and rpg games. FUN FACT: A big fan of puns, and may sneak some into assignments

- **Hajin Jung** - BCIT CST Student who enjoys programming, and learning new technologies.

## Acknowledgements
- Images are for demonstration and testing purposes only.
- Code snippets were adapted from resources such as [BCIT COMP 1800 Demos], [Bootstrap] (https://getbootstrap.com/), SweetAlert2 (https://sweetalert2.github.io/), and [MDN WebDocs] (https://developer.mozilla.org/).
- Icons sourced from [BootstrapIcons] (https://icons.getbootstrap.com/), images sourced from [Unsplash](https://unsplash.com/), and fonts sourced from [Google Fonts] (https://fonts.google.com/).


## Limitations and Future Work

### Limitations
- No search/filter option
- No notifications enabled
- profile, settings, and help are non functional
- No adding people feature

### Future Work
- Add option to search by goal/post name and description
- Add notifications for due dates
- Allow user to personalize their profile
- Create FAQ help page
- Allow user to add other users as goal buddies or friends
- Create auto-update feature, so that a post linked to a created goal can auto update when a step is finished
