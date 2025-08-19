# Rick and Morty App: GraphQL and Error Handling

This project is a React application built with Next.js and styled with Tailwind CSS, designed to interact with the Rick and Morty GraphQL API. This specific version, `alx-graphql-0x03`, focuses on implementing robust error handling using **React Error Boundaries**.

## Key Features

* **GraphQL Integration**: Fetches character data from the Rick and Morty GraphQL API.
* **Error Boundary Component**: A reusable React `ErrorBoundary` component that gracefully handles JavaScript errors in the component tree.
* **Centralized Error Handling**: The `ErrorBoundary` is implemented at the top level of the application (`pages/_app.tsx`) to prevent the entire app from crashing.
* **Error Logging**: Integration with Sentry for professional-grade error monitoring and logging.
* **Testable Components**: Includes a dedicated `ErrorProneComponent` to easily test the error boundary functionality.

## Project Structure

* `components/`: Contains all reusable React components, including `ErrorBoundary.tsx`.
* `pages/`: Next.js pages, including the main `_app.tsx` file where the `ErrorBoundary` is implemented.

## Getting Started

Follow these steps to set up and run the project locally.

### Prerequisites

* Node.js (LTS version recommended)
* npm

### Installation

1.  Clone the repository and navigate to the project directory:

    ```bash
    git clone [https://github.com/your-username/alx-graphql-0x03.git](https://github.com/your-username/alx-graphql-0x03.git)
    cd alx-graphql-0x03/alx-rick-and-morty-app
    ```

2.  Install the project dependencies:

    ```bash
    npm install
    ```

### Running the Application

To start the development server, run:

```bash
npm run dev