# Jeric D. Abule - CV

This repository contains the personal CV of Jeric D. Abule, built with clean HTML and CSS.

## Features

- **Responsive Design**: Looks great on both desktop and mobile devices.
- **Print-Friendly**: Includes a print button and optimized styles for printing.
- **Inline Favicon**: A self-contained SVG favicon (📄).
- **Netlify Ready**: Pre-configured for easy deployment on Netlify.

## How to View Locally

To view the CV locally, you can use Python's built-in HTTP server:

1.  **Open your terminal** and navigate to the project directory:

    ```bash
    cd c:\Users\johnw\jeric-abule
    ```

2.  **Run the Python server**:

    ```bash
    python -m http.server 8000
    ```

3.  **Open in browser**: Go to `http://localhost:8000` to view the CV.

## Deployment

This project is configured for [Netlify](https://www.netlify.com/).

-   **`netlify.toml`**: Contains build and redirect configurations for seamless deployment.
-   **Automatic Deploys**: Once connected to your GitHub/GitLab repository, Netlify will automatically deploy any changes.

## Project Structure

-   `index.html`: The main HTML file containing the CV content, styling, and inline favicon.
-   `netlify.toml`: Configuration for Netlify deployment.
-   `public/profile_photo.jpg`: The profile photo used in the CV.
-   `README.md`: Project documentation.
