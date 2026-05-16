Izzy Agreste - Animated Business Card
A stylish, interactive business card webpage featuring smooth animations and a modern design. Perfect for showcasing your professional identity online.
1.	Features:
•	Interactive Name Animation: Each letter bounces individually when you hover over the name
•	Responsive Design: Clean, centered layout with elegant styling
•	Smooth Hover Effects: Interactive elements that respond to user interactions
•	Professional Aesthetic: Warm color palette with subtle shadows
•	Lightweight: Pure HTML and CSS, no dependencies required
2.	Design Highlights:
a.	Color Scheme
•	Primary Brown: #2a1b14 - Used for borders and text
•	Background: #f5f2ef - Warm, light cream color
•	Accents: Soft gray shadows for depth
b.	Typography
•	Bold, large name display with staggered bounce animation
•	Clean, readable font hierarchy
•	Text shadows for subtle depth
c.	Project Structure
            ├── businesscard.html           # Main HTML file
            ├── style_bcard.css      # Stylesheet with animations
            └── Profile pic 1.jpg # Profile image 
3.	Getting Started:
a.	Prerequisites
•	A modern web browser (Chrome, Firefox, Safari, Edge)
•	No dependencies or installations needed!
b.	Installation
•	Clone or download this repository
•	Ensure your file structure matches the project layout above
•	Update the image path in index.html if needed: 
•	<img src="../Images/Profile pic 1.jpg" alt="Izzy's starring bad" class="avatar">
•	Open index.html in your web browser
4.	How It Works:
a.	Name Bounce Animation
           Hover over the name to trigger a cascading bounce effect where each letter bounces              
           independently with a staggered delay, creating a wave-like motion.
•	Animation Duration: 0.8s ease-in-out
•	Stagger Delay: 0.1s between each letter
•	Movement: ±10px vertical translation
b.	Avatar
•	Shape: Slightly rounded rectangle with double border
•	Size: 150px × 150px
•	Border Style: 2px double brown border
5.	Customization:
a.	Change Profile Information
Edit these lines in index.html:       <span>I</span><span>z</span><span>z</span><span>y</span><span></span><span>A</span><span>g</span><span>r</span><span>e</span><span>s</span><span>t</span><span>e</span>
<!-- Change to your name - remember to wrap each letter in <span> tags -->
<p class="font"> Frontend Developer </p>  <!-- Your title -->
<h4 class="font"> Paris, France </h4>      <!-- Your location -->
b.	Adjust Colors
Modify these values in style_bcard.css:
/* Primary color */
border: 2px solid #2a1b14;
color: #2a1b14;

/* Background color */
background-color: #f5f2ef;
/* Text shadow color */
text-shadow: 2px 2px 4px gray;
c.	Modify Animation Speed
In style_bcard.css, adjust the animation values:
/* Animation duration */
animation: bounce 0.8s ease-in-out infinite;
/* Animation stagger delay */
.name:hover span:nth-child(2){
   	animation-delay: 0.1s;  /* Change this value */
}
d.	Change Avatar Size
In style_bcard.css:
.avatar{
    	width: 150px;  /* Change this value */
   	 border-radius: 5%;
   	 border: 2px double #2a1b14;
}
6.	Responsive Design:
The card is optimized for desktop viewing. For mobile responsiveness, consider adding:
@media (max-width: 768px) {
    	.card {
       	 width: 90%;
     	 flex-direction: column;
        	align-items: center;
    }
}
7.	Animation Details:
a.	Bounce Keyframes
@keyframes bounce{
    	0%   { transform: translateY(0); }      /* Start position */
    	25%  { transform: translateY(-10px); }  /* Up movement */
    	75%  { transform: translateY(5px); }    /* Down movement */
    	100% { transform: translateY(0); }      /* Back to start */
}
8.	 Tips & Tricks:
•	Profile Picture: Use a square image (ideally 200×200px) for best results
•	Name Length: For longer names, consider adjusting font-size in .name span
•	Animation Delay: Adjust stagger delays for different name lengths
•	Hover Effects: The card includes both name and h3 hover animations - customize as needed
9.	Known Issues & Limitations:
•	Animation delay stagger is hardcoded for 12 characters (current name length)
•	For longer/shorter names, you may need to adjust animation delays manually
•	Best viewed on desktop - consider adding media queries for mobile
a.	Browser Compatibility
Browser	Support
Chrome	✅ Full
Firefox	✅ Full
Safari	✅ Full
Edge	✅ Full
IE 11	⚠️ Partial
10. Future Enhancements:
•	[ ] Mobile responsive design with media queries
•	[ ] Dark mode toggle
•	[ ] Multiple animation themes
•	[ ] Contact information expandable menu
•	[ ] Social media links
•	[ ] Print-friendly version
•	[ ] Dynamic character animation generator
11. License:
This project is open source and available under the MIT License.
12. About:
Created by Ankita Singh
Frontend Developer | Bengaluru, India
________________________________________
Made with 🎨 HTML & CSS | No JavaScript required

