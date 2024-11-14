This documentation outlines the structure, layout, and styling of the HTML pages used in the Splitwise clone application. It describes the key visual elements, the purpose of the CSS styling, and the improvements made to ensure a clean, modern, and user-friendly interface.

Key Visual Features and Components
1. Layout and Structure
Grid Layout
The application uses a grid layout to organize the content on the home page and other sections like friends management, groups management, and transaction history.
On the home page, cards are displayed in a two-column grid format (grid-template-columns: repeat(2, 1fr)), ensuring that the content is well-aligned and easy to read.
Responsive Design
The layout and elements are designed to adapt to different screen sizes. The grid layout ensures that on smaller screens, such as mobile devices, the content is still presented in a manageable format, with cards adjusting automatically to the screen width.
2. Background and Aesthetics
Background Image and Blur Effect
A background image (https://i.postimg.cc/v81Rq1Qx/splitwise-background-image.png) is set as the main visual element for the page.
The background is blurred using filter: blur(5px) to create a subtle visual effect that ensures the background doesn’t distract from the main content. This gives a modern and clean aesthetic while maintaining content clarity.
Background Gradient
For added visual depth, a linear gradient is used in conjunction with the background image on the body for certain pages like the home page. This gradient smoothly transitions from one color to another, creating a professional look that aligns with the app's overall aesthetic.
Content Layering
The content is displayed above the blurred background using position: relative and z-index: 1 to ensure that it stands out against the blurred image. This allows the content to be legible and clear, even when the background is visually altered.
3. Card Design and Interactivity
Card Layout
The cards on the home page (Friends, Groups, User Activity, Account) are designed to be interactive and visually distinct.
Each card has:
A border (border: 2px solid #4caf50) to give it a clean edge.
Rounded corners (border-radius: 12px) for a smooth, modern appearance.
Padding and box-shadow to create a 3D effect that adds visual depth and makes the content more engaging.
Hover Effects
Cards have a hover effect where they slightly move upwards (transform: translateY(-10px)) and gain a stronger box-shadow (box-shadow: 0 8px 16px rgba(0, 0, 0, 0.2)), providing interactive feedback to users when they hover over a card. This makes the interface more interactive and visually appealing.
4. Typography and Text Styling
Font Choice and Size
Arial, sans-serif is used as the primary font throughout the app, ensuring a clean and readable look. The font size is adjusted based on the context, with larger sizes for headings (font-size: 2rem) and smaller sizes for general text.
Text Shadow and Color
Text shadow (text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3)) is applied to headings, like the "Welcome Back" heading, to make the text stand out and create depth, improving visibility against the background.
Color scheme:
A green color (#388e3c) is used for headings and clickable links to maintain consistency with the app’s color theme, ensuring that the text is both readable and visually appealing.
5. Button and Link Styling
Buttons
Buttons (e.g., Back to Home) have a green background (background-color: #388e3c) that changes to a darker green (background-color: #45a049) on hover. This creates a visually appealing call-to-action button that users can easily interact with.
The button's font size is set to 1.2rem, making it easily readable.
Links
Text links are styled with color: #388e3c and font-size: 1.2rem, providing a consistent and clear visual for interactive elements like the "Back to Home" link.
Links also have a hover effect (text-decoration: underline) to indicate interactivity.
6. Navigation and Layout Adjustments
Centered Content
The entire page is structured so that the content (such as the cards) is centered using the Flexbox model (display: flex; justify-content: center; align-items: center;), ensuring that the layout is well-organized and visually appealing across devices.
Margin and Padding
Margins and paddings are carefully applied throughout the design to create adequate space between elements, such as the logo and the cards, as well as the content and the page edges, ensuring that the page does not feel cramped.
7. Overall Visual and Functional Enhancements
Card Content
Each card contains:
An icon image representing the category (e.g., Friends, Groups).
A heading (<h3>) with the name of the section, such as "Friends", "Groups", etc.
When hovered, the cards slightly elevate and show a shadow, making the page feel more interactive and engaging.
Usability and Interactivity
The Back to Home link is positioned clearly at the bottom of the content, ensuring that users can easily navigate back to the home page when needed. This improves the overall user experience and enhances navigation.
8. Mobile Responsiveness
The page layout is designed to adapt to different screen sizes:

Grid layout: The cards adjust automatically for smaller screen sizes by switching from a 2-column layout to a single column layout on smaller screens, making the page mobile-friendly.
Text size adjustments: The font sizes and paddings are designed to be scalable, ensuring readability on mobile devices.