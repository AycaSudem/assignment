# React Product Dashboard

## Project Description
This project is a simple React application developed to demonstrate core React concepts such as components, props, state management, conditional rendering, controlled inputs, list rendering, and component composition.

All data used in the project is static and hard-coded. No external libraries, APIs, or advanced React features were used.

---

## Project Structure
The project follows a clean and modular component structure:

- **App.jsx**  
  The root component that manages application state and controls UI behavior.

- **ProductList.jsx**  
  Responsible for rendering a list of products using the `map()` function.

- **Product.jsx**  
  A reusable, stateless component that displays individual product information.

- **Card.jsx**  
  A layout component that uses the `children` prop for component composition and visual grouping.

---

## React Concepts Used
- Functional components
- `useState` for state management
- Props for data passing
- Controlled input elements
- Conditional rendering
- List rendering with unique keys
- Component composition using `children`

---

## Challenges Faced
The main challenge was structuring the application so that all UI behavior is controlled by React state instead of manual DOM manipulation. This project helped reinforce React’s declarative and component-based approach.

---

## Notes
- No `useEffect`, Context API, reducers, or external libraries were used.
- The project was created using Vite and React.
- `node_modules` is excluded from the repository.
