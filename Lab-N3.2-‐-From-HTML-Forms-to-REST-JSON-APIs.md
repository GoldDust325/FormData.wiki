# Lab N3.2: From HTML Forms to REST/JSON APIs

## Project Overview

This lab extends the FormData Node.js and Express application developed in Lab N3.1.

The purpose is to compare traditional HTML form submissions with modern REST/JSON communication using JavaScript `fetch()`.

Both methods allow users to submit customer information, but they handle server responses differently.

## 1. Traditional HTML Form Submission

The original application uses HTML forms to submit customer information directly to the Express server.

**Process:**

Browser → HTML Form → Express Route → HTML Response

- The form uses the POST method.
- Express receives the submitted name and email.
- The server generates an HTML response.
- The browser navigates to the response page.

The original HTML forms were preserved for comparison.

## 2. REST/JSON API Implementation

A new Express endpoint was created in `routes/index.js`.

**Endpoint:** `POST /api/customer`

The endpoint receives customer information as JSON and returns a JSON response.

Example response:

```json
{
  "message": "Welcome Test Student",
  "email": "test@example.com"
}
```

The endpoint was successfully tested using PowerShell's `Invoke-RestMethod`.

**Screenshot: Successful REST API Test**

![REST API Test](https://github.com/user-attachments/assets/dd930c72-9899-4834-81c2-a5b907cfae95)

## 3. JavaScript Fetch Implementation

A new customer form was added to `views/index.ejs`.

The form uses JavaScript `fetch()` to communicate with the Express backend.

**Process:**

Browser → JavaScript fetch() → Express REST API → JSON Response → Page Update

The implementation uses:

- `event.preventDefault()` to stop traditional form submission.
- `fetch()` to send an HTTP POST request.
- `JSON.stringify()` to send customer information as JSON.
- `response.json()` to read the server's response.
- `textContent` to update the webpage without reloading.

## 4. Testing Results

The REST/JSON form was tested locally at:

http://localhost:3000/

**Test Data:**

- Name: REST Test
- Email: [resttest@example.com](mailto:resttest@example.com)

**Successful Response:**

`Welcome REST Test | Email: resttest@example.com`

The browser remained on the same page while the response was displayed.

**Screenshot: Successful Fetch Form Submission**

![Fetch Form Submission](https://github.com/user-attachments/assets/481b4d21-3ea2-46a0-961b-02ce7fcd18a0)

## 5. Traditional HTML vs. REST/JSON

| Traditional HTML Forms | JavaScript REST/JSON |
|---|---|
| Browser submits HTML form | JavaScript sends fetch() request |
| Express receives form data | Express receives JSON |
| Server returns HTML | Server returns JSON |
| Browser navigates to response page | Current page updates dynamically |
| Full-page navigation | No full-page reload |

## 6. GitHub Repository and Contributions

**Repository:** https://github.com/GoldDust325/FormData

**Development Branch:** `lab-n3.2`

**Commit:** `c58c73e`

**Modified Files:**
- `routes/index.js`
- `views/index.ejs`

The N3.2 code was committed and pushed to a separate GitHub branch to preserve the working N3.1 deployment.

[[View Lab N3.2 Source Code](https://github.com/GoldDust325/FormData/tree/lab-n3.2)](https://github.com/GoldDust325/FormData/tree/lab-n3.2)

[[View GitHub Contributors](https://github.com/GoldDust325/FormData/graphs/contributors)](https://github.com/GoldDust325/FormData/graphs/contributors)

## 7. Individual Contribution

GoldDust325 implemented the REST/JSON endpoint, developed the JavaScript fetch-based customer form, tested both components, and committed the changes to GitHub.

## Conclusion

Lab N3.2 demonstrates the difference between traditional HTML form submissions and modern REST/JSON API communication.

Both implementations use the Express backend, but the REST version allows JavaScript to update the webpage without navigating away from the current page.