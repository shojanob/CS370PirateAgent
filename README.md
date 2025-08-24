# CS370PirateAgent
Full Stack Web Application – README
Architecture

This project implemented a full stack web application that served both customer-facing and administrative sides. On the frontend, I used a mix of Express HTML templates, vanilla JavaScript, and a single-page application (SPA) design. Express HTML templates provided fast rendering of static content and a simple way to build structured layouts. JavaScript enabled client-side interactivity and dynamic behavior, while the SPA approach allowed smoother user experiences without full page reloads. Together, this created a balance between quick server-side rendering and modern client-side responsiveness.

On the backend, the application used a NoSQL MongoDB database. MongoDB was chosen because it provides flexibility in handling unstructured and semi-structured data, making it easier to evolve the schema as the application’s features expanded. This was especially important since both customer data and admin records could vary in structure. The JSON-like storage format also made data exchange between frontend and backend more seamless.

Functionality

One key piece of functionality in the app was the use of JSON (JavaScript Object Notation) as the medium between frontend and backend. JSON is not the same as JavaScript; rather, it’s a text-based data format that is language-independent, making it lightweight and easy to parse across systems. JSON tied the project together by providing a consistent way to serialize data (from MongoDB) and transmit it over API endpoints, which the frontend could then consume and render.

During development, I refactored code to improve both functionality and efficiency. For example, reusable UI components (like form inputs and navigation elements) were abstracted into partials and functions. This reduced duplication, simplified debugging, and made it easier to update styles or logic in one place rather than across multiple files. Refactoring also improved maintainability and scalability of the app.

Testing

The project required testing of methods, endpoints, and security layers. I tested API endpoints for CRUD operations (create, read, update, delete) to ensure they correctly handled both valid and invalid requests. Security testing was especially important for the admin login authentication, which I implemented using hashed passwords and session management.

Adding authentication created some challenges in testing since endpoints now required secure tokens or sessions to access. To handle this, I tested both unauthenticated and authenticated scenarios to confirm that unauthorized users were blocked and that legitimate users could securely perform actions. This process reinforced my understanding of how middleware, HTTP methods, and RESTful routing work together in a secure full stack application.

Reflection

This course helped me connect all the pieces of full stack development into one cohesive project. I strengthened my ability to design secure and scalable systems while also polishing skills in Express, MongoDB, REST APIs, and frontend interactivity. More importantly, I learned to think critically about data flow, system architecture, and the role of security in building user trust.

Professionally, I feel more marketable as a developer because I can demonstrate not just coding ability, but also a grasp of end-to-end system design. I now have hands-on experience with building, securing, and testing a full stack application—skills that are in demand across the software industry. This project was a valuable step toward my career goals in AI and software engineering.
