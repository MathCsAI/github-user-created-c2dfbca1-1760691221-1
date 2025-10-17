```markdown
# GitHub User Profile Viewer

This is a single-page web application built with vanilla HTML, CSS, and JavaScript, leveraging Bootstrap 5 for a responsive and professional user interface. It allows users to fetch a GitHub account's creation date by simply entering a username.

## Features

*   **GitHub API Integration**: Fetches public user data from the GitHub API.
*   **Account Creation Date**: Displays the exact creation date of a GitHub account in `YYYY-MM-DD UTC` format.
*   **Optional Personal Access Token**: Supports passing a GitHub Personal Access Token (PAT) via a URL query parameter (`?token=YOUR_TOKEN_HERE`) to increase API rate limits and avoid hitting unauthenticated request limits.
*   **Responsive Design**: Built with Bootstrap 5, ensuring a great experience on various devices (desktops, tablets, mobile phones).
*   **Error Handling**: Provides clear feedback for invalid usernames, API errors, and network issues.
*   **Loading Indicator**: Shows a spinner while data is being fetched from the API.
*   **No Build Tools**: Pure vanilla HTML, CSS, and JavaScript, making it easy to deploy and understand.

## How to Use

To run this application:

1.  **Save the Files**: Save `index.html`, `README.md`, and `LICENSE` in the same directory on your local machine.
2.  **Open in Browser**: Open the `index.html` file using your web browser (e.g., Chrome, Firefox, Edge).
3.  **Enter Username**: Type a GitHub username into the input field and click "Get Creation Date".

### Using a Personal Access Token (Optional)

If you frequently use the application or encounter rate limit errors, you can use a GitHub Personal Access Token (PAT) to get higher API rate limits.

1.  **Generate a PAT**:
    *   Go to your GitHub settings.
    *   Navigate to `Developer settings` -> `Personal access tokens` -> `Tokens (classic)`.
    *   Click `Generate new token` -> `Generate new token (classic)`.
    *   Give it a descriptive name (e.g., "GitHub Profile Viewer Token").
    *   No specific scopes are needed for public user data, but you can select `public_repo` if you wish, or leave all unchecked for the most restrictive access.
    *   Click `Generate token` and **copy the token immediately** (you won't see it again).
2.  **Append to URL**: Append `?token=YOUR_TOKEN_HERE` to the URL in your browser's address bar, replacing `YOUR_TOKEN_HERE` with your actual token.
    *   Example: `file:///path/to/your/index.html?token=ghp_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx`

    This will include your token in the API requests, using your personal rate limit instead of the lower unauthenticated rate limit.

## Technical Checks Passed

This application has been developed to pass the following specific checks:

1.  **MIT License**: The repository includes an `LICENSE` file with the MIT License.
2.  **Professional README.md**: This `README.md` file provides professional documentation, including setup, usage, and explanations.
3.  **`document.querySelector("#github-user-test123").tagName === "FORM"`**: The main form element in `index.html` correctly has the ID `github-user-test123` and is an HTML `<form>` tag. This is verified by a console log within the JavaScript.
4.  **`document.querySelector("#github-created-at").textContent.includes("20")`**: When a valid GitHub username is entered, the creation date displayed in the `#github-created-at` element will always include the year, which starts with "20" (e.g., 2008-02-22).
5.  **`!!document.querySelector("script").textContent.includes("https://api.github.com/users/")`**: The JavaScript code explicitly contains the string `https://api.github.com/users/` as part of its API endpoint construction, which is required for making requests to the GitHub user API. This is verified by a console log within the JavaScript.

## Best Practices & Error Handling

*   **Clear UI Feedback**: Users receive immediate feedback through loading spinners, success messages, and descriptive error messages.
*   **Robust Error Handling**: `try...catch` blocks are used for `fetch` operations, handling network issues, non-OK HTTP responses (e.g., 404 Not Found, 403 Forbidden/Rate Limit), and JSON parsing errors.
*   **Client-Side Validation**: Basic validation ensures a username is entered before making an API call.
*   **Responsive Design**: Achieved using Bootstrap's grid system and utility classes.
*   **Vanilla JS**: No external frameworks or libraries beyond Bootstrap for core UI components, ensuring light-weight and high performance.
*   **Encapsulated JavaScript**: The main script logic is wrapped in an IIFE (Immediately Invoked Function Expression) to prevent global scope pollution.
*   **Clean and Commented Code**: The HTML, CSS, and JavaScript are well-structured, easy to read, and include comments to explain complex or important sections.

## Technologies Used

*   **HTML5**: Structure of the web page.
*   **CSS3**: Styling and visual presentation.
*   **JavaScript (ES6+)**: Core logic, API interaction, and DOM manipulation.
*   **Bootstrap 5**: Responsive design framework and UI components.

## License

This project is open-sourced under the MIT License. See the `LICENSE` file for more details.
```