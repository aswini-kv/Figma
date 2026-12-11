<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/e6f23a42-cfeb-44bb-959f-1eb3f34fd437" /># Ex08 Event Registration Web Application
## Date:11/12/2026

## AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:

### Step 1:
Use frames to represent screens or sections.

### Step 2:
Add column grids for consistent spacing and alignment.

### Step 3:
Insert shapes, text, buttons, and icons.

### Step 4:
Use Auto Layout for flexible, responsive design.

### Step 5:
Define color, text, and effect styles globally for consistency.

### Step 6:
Name layers logically and group related elements.

### Step 6:
Link frames to show navigation or interactions.

### Step 7:
Select the specific frame while generating code using Anima plugin.

## CODE:
```
Home page

index.html
<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="styleguide.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="home-page" ><img class="img" src="img/638c8b55ffe5656e5b6157498fd9a8f1-1.png" />
<img class="logo" src="img/logo-1.png" />
<div class="rectangle" ></div>
<div class="euphoria" >Euphoria <br/>&nbsp;&nbsp;&nbsp;&nbsp;2026</div>
<div class="div" ></div>
<div class="rectangle-2" ></div>
<div class="text-wrapper" >Register</div>
<div class="text-wrapper-2" >Login</div></div>
</body>
</html>

global.css
@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "New Rocker-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "New Rocker-Regular";
  src: local("New Rocker-Regular");
}
/* @FONTWARNING[{"type": "restricted", "family": "IM FELL Double Pica SC-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "IM FELL Double Pica SC-Regular";
  src: local("IM FELL Double Pica SC-Regular");
}

style.css
.home-page {
  background-color: #ffffff;
  width: 100%;
  min-width: 625px;
  min-height: 899px;
  position: relative;
}

.home-page .img {
  position: absolute;
  top: 0;
  left: 0;
  width: 625px;
  height: 899px;
  aspect-ratio: 0.75;
  object-fit: cover;
}

.home-page .logo {
  position: absolute;
  top: 17px;
  left: calc(50.00% - 305px);
  width: 609px;
  height: 93px;
  aspect-ratio: 6.65;
  object-fit: cover;
}

.home-page .rectangle {
  position: absolute;
  top: 3px;
  left: 8px;
  width: 602px;
  height: 122px;
  background-color: var(--color-icon-default-default);
  opacity: 0.2;
}

.home-page .euphoria {
  position: absolute;
  top: calc(50.00% - 288px);
  left: calc(50.00% - 126px);
  width: 305px;
  text-shadow: 0px 4px 4px #00000040;
  font-family: "New Rocker-Regular", Helvetica;
  font-weight: 400;
  color: #e8dcfa;
  font-size: 64px;
  letter-spacing: 0;
  line-height: normal;
}

.home-page .div {
  position: absolute;
  top: 458px;
  left: 186px;
  width: 250px;
  height: 71px;
  background-color: #d9d9d9;
  border-radius: 5px;
  opacity: 0.6;
}

.home-page .rectangle-2 {
  position: absolute;
  top: 613px;
  left: 186px;
  width: 250px;
  height: 71px;
  background-color: #d9d9d9;
  border-radius: 5px;
  opacity: 0.6;
}

.home-page .text-wrapper {
  position: absolute;
  top: 629px;
  left: 253px;
  text-shadow: 0px 4px 4px #00000040;
  font-family: "IM FELL Double Pica SC-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.home-page .text-wrapper-2 {
  position: absolute;
  top: 474px;
  left: 267px;
  text-shadow: 0px 4px 4px #00000040;
  font-family: "IM FELL Double Pica SC-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

styleguide.css
:root {
  --color-icon-default-default: var(--color-primitives-gray-900);
  --color-primitives-gray-900: rgba(30, 30, 30, 1);
  --color-primitives-white-1000: rgba(255, 255, 255, 1);
}

/*

To enable a theme in your HTML, simply add one of the following data attributes to an HTML element, like so:

<body data-color-mode="SDS-light">
    <!-- the rest of your content -->
</body>

You can apply the theme on any DOM node, not just the `body`

*/

[data-color-mode="SDS-light"] {
  --color-icon-default-default: var(--color-primitives-gray-900);
}

[data-color-mode="SDS-dark"] {
  --color-icon-default-default: var(--color-primitives-white-1000);
}

Event Page

index.html

    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="events-page" ><img class="img" src="img/55ef3f9044f33190c98a254586b9bb10-1.png" />
<div class="text-wrapper" >Concert lineup</div>
<p class="a-night-of-magic" >A night of Magic &amp; Music</p>
<img class="rectangle" src="img/rectangle-4.svg" />
<p class="live-band" >Live Band Performance<br/>Solo Singing<br/>Musical Orchestra<br/>Dj Night<br/>Special Guest Performance<br/>Dance Performance<br/>Open Mic</p></div>
</body>
</html>

global.css
@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "New Rocker-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "New Rocker-Regular";
  src: local("New Rocker-Regular");
}
/* @FONTWARNING[{"type": "restricted", "family": "Kaushan Script-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Kaushan Script-Regular";
  src: local("Kaushan Script-Regular");
}
/* @FONTWARNING[{"type": "restricted", "family": "Crimson Text-Italic", "weight": "400", "style": "italic", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Crimson Text-Italic";
  src: local("Crimson Text-Italic");
}

style.css
.events-page {
  background-color: #ff4cf9;
  width: 100%;
  min-width: 625px;
  min-height: 899px;
  position: relative;
}

.events-page .img {
  position: absolute;
  top: 0;
  left: 0;
  width: 625px;
  height: 899px;
  aspect-ratio: 0.75;
  object-fit: cover;
}

.events-page .text-wrapper {
  position: absolute;
  top: 136px;
  left: 159px;
  text-shadow: 0px 10px 4px #00000040;
  font-family: "New Rocker-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 50px;
  letter-spacing: 0;
  line-height: normal;
}

.events-page .a-night-of-magic {
  position: absolute;
  top: 197px;
  left: 148px;
  opacity: 0.6;
  font-family: "Kaushan Script-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.events-page .rectangle {
  position: absolute;
  top: 274px;
  left: 43px;
  width: 539px;
  height: 521px;
}

.events-page .live-band {
  position: absolute;
  top: 322px;
  left: 70px;
  font-family: "Crimson Text-Italic", Helvetica;
  font-weight: 400;
  font-style: italic;
  color: #ffffff;
  font-size: 40px;
  letter-spacing: 0;
  line-height: 68px;
}

Event Registration

index.html
    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="styleguide.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="event-registration" ><img class="img" src="img/f01584910bb9520fc74877b87e7fc3d1-1.png" />
<div class="text-wrapper" >Concert Registration Form</div>
<div class="rectangle" ></div>
<div class="div" >Full name</div>
<div class="rectangle-2" ></div>
<div class="text-wrapper-2" >Gender</div>
<div class="rectangle-3" ></div>
<div class="rectangle-4" ></div>
<div class="text-wrapper-3" >Register No.</div>
<div class="rectangle-5" ></div>
<div class="text-wrapper-4" >Department</div>
<div class="rectangle-6" ></div>
<div class="rectangle-7" ></div>
<div class="text-wrapper-5" >Book Now</div>
<div class="text-wrapper-6" >Mobile no.</div>
<div class="text-wrapper-7" >Email id</div></div>
</body>
</html>

global.css
@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}

@font-face {
  font-family: "New Rocker-Regular";
  src: local("New Rocker-Regular");
}

@font-face {
  font-family: "Crimson Text-Italic";
  src: local("Crimson Text-Italic");
}

style.css
@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}

@font-face {
  font-family: "New Rocker-Regular";
  src: local("New Rocker-Regular");
}

@font-face {
  font-family: "Crimson Text-Italic";
  src: local("Crimson Text-Italic");
}

styleguide.css
:root {
  --color-icon-default-tertiary: var(--color-primitives-gray-400);
  --color-primitives-gray-400: rgba(179, 179, 179, 1);
  --color-primitives-white-400: rgba(255, 255, 255, 0.4);
}

/*

To enable a theme in your HTML, simply add one of the following data attributes:

<body data-color-mode="SDS-light">
    <!-- the rest of your content -->
</body>

You can apply the theme on any DOM node, not just the `body`

*/

[data-color-mode="SDS-light"] {
  --color-icon-default-tertiary: var(--color-primitives-gray-400);
}

[data-color-mode="SDS-dark"] {
  --color-icon-default-tertiary: var(--color-primitives-white-400);
}

Contact Page

index.html
<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="contact-page" ><img class="img" src="img/3ccefd4676762687519397_FINISH_THIS_NAME" />
<div class="text-wrapper" >Thank You!</div>
<p class="get-ready-for-a" >&#34;Get ready for a night filled with music, <!-- FINISH THIS LINE --></p>
<p class="div" >SEE YOU AT THE CONCERT!</p>
<div class="text-wrapper-2" >Contact us</div>
<p class="email" ><span class="span" >Email: </span>
<span class="text-wrapper-3" >saveethaengineeringcollege@gmail.com<br/></span>
<span class="span" >Phone no</span>
<span class="text-wrapper-3" >:&nbsp;&nbsp;7418355404</span></p>
<img class="rectangle" src="img/rectangle-12.png" /></div>
</body>
</html>

global.css
@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}

@font-face {
  font-family: "New Rocker-Regular";
  src: local("New Rocker-Regular");
}

@font-face {
  font-family: "Kaushan Script-Regular";
  src: local("Kaushan Script-Regular");
}

@font-face {
  font-family: "Cormorant SC-Regular";
  src: local("Cormorant SC-Regular");
}

@font-face {
  font-family: "Ysabeau Infant-Regular";
  src: local("Ysabeau Infant-Regular");
}

style.css
.contact-page {
  background-color: #ffffff;
  width: 100%;
  min-width: 625px;
  min-height: 899px;
  position: relative;
}

.contact-page .img {
  position: absolute;
  top: 0;
  left: 0;
  width: 625px;
  height: 899px;
  aspect-ratio: 0.56;
  object-fit: cover;
}

.contact-page .text-wrapper {
  position: absolute;
  top: 382px;
  left: 203px;
  font-family: "New Rocker-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 40px;
  letter-spacing: 0;
  line-height: 68px;
  white-space: nowrap;
}

.contact-page .get-ready-for-a {
  position: absolute;
  top: 450px;
  left: 116px;
  /* MISSING: rest of this block */
}

.contact-page .div {
  position: absolute;
  top: 542px;
  left: 148px;
  opacity: 0.8;
  font-family: "New Rocker-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 25px;
  letter-spacing: 0;
  line-height: 32px;
  white-space: nowrap;
}

.contact-page .text-wrapper-2 {
  position: absolute;
  top: 668px;
  left: 262px;
  font-family: "New Rocker-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 25px;
  letter-spacing: 0;
  line-height: 32px;
  white-space: nowrap;
}

.contact-page .email {
  position: absolute;
  top: 700px;
  left: 86px;
  width: 453px;
  font-family: "Cormorant SC-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 25px;
  text-align: center;
  letter-spacing: 0;
  line-height: 32px;
}

.contact-page .span {
  font-family: "Cormorant SC-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 25px;
  letter-spacing: 0;
  line-height: 32px;
}

.contact-page .text-wrapper-3 {
  font-family: "Ysabeau Infant-Regular", Helvetica;
}

.contact-page .rectangle {
  position: absolute;
  top: 24px;
  left: 0;
  width: 625px;
  height: 128px;
}

```

## OUTPUT:
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/248efc9e-4401-4d9b-90f0-42dcb97d329d" />


## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
