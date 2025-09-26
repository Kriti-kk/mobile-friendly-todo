# Task 4-2: Make a Website Mobile-Friendly Using CSS Media Queries  

This project is part of the Web Development Internship tasks.  
The goal of Task 4-2 was to convert a desktop-only webpage into a mobile-friendly, responsive design using CSS media queries.  


## 📌 Objective  
- Apply media queries to adapt the layout for tablets (≤768px) and mobiles (≤480px).  
- Ensure navigation (hamburger + side panel) works on smaller devices.  
- Prevent overflow and scrolling issues.  
- Follow mobile-first responsive design principles.  


## 🛠 Features Implemented  
1. Responsive Layout  
   - At ≤768px (tablet):  
     - Reduced padding & font sizes for better fit.  
     - Scaled app width to `80vw`.  
   - At ≤480px (mobile):  
     - Input row stacked vertically.  
     - Buttons expanded to full width.  
     - Task input resized with rounded corners.  
     - Panel resizes to 80% of viewport width.  

2. Navigation (Hamburger Menu)  
   - Desktop: shows app title and hamburger icon.  
   - Mobile: hamburger toggles saved-lists panel with slide animation.  

3. Overflow Fixes  
   - Used `word-wrap: break-word;` in task items to prevent text overflow.  
   - Container widths use vw and percentages for flexibility.  

4. Design Polish  
   - Comic Sans playful theme with soft pink color palette.  
   - Buttons and inputs styled with hover/focus states.  
   - Smooth panel slide-in/out with CSS transitions.  


## 📂 Files in Repo  
- `index.html` → App structure with viewport meta tag.  
- `style.css` → Full responsive design with media queries.  
- `script.js` → Task logic (add, delete, save lists, hamburger toggle).  
- `README.md` → Documentation of the project.  


## 🔍 Key Concepts Learned  
- Media Queries and breakpoints (`@media (max-width: 768px)` and `@media (max-width: 480px)`).  
- Mobile-first design – layouts stack vertically and expand fluidly.  
- Viewport meta tag importance for responsiveness.  
- Handling overflow with flexible CSS units (`%`, `vw`, `rem`).  
- Flexbox for responsive alignment.  


## 📸 Screenshots  

# 🖥 Desktop View (1366 × 768)  
![Desktop Screenshot](desktop_screenshot.png)  

# 📱 Tablet View (768 × 1024)  
![Tablet Screenshot](tablet_screenshot.png)  

# 📱 Mobile View (375 × 667)  
![Mobile Screenshot](mobile_screenshot.png)  
