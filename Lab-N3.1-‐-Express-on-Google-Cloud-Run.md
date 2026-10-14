
Lab N3.1: Express on Google Cloud Run

## Project Overview

This lab demonstrates the development and deployment of a Node.js and Express application using WebStorm, GitHub, Google Cloud Build, and Google Cloud Run.

The application demonstrates how Express handles GET and POST requests, processes HTML form data, and generates responses.

## 1. Local Application Testing

The FormData application was successfully started in WebStorm using `npm start` and tested at `http://localhost:3000`.

The New Customer Form was tested by submitting a name and email address. Express successfully processed the information and returned the expected response.

**Screenshot: Local Application**

![Local Application](https://github.com/user-attachments/assets/67f0d73e-8fcf-44f2-8786-8d1e19f2dd0a)

**Screenshot: Local Form Submission Result**

![Local Form Results](https://github.com/user-attachments/assets/747d16f6-3077-4bfb-a34b-de4c9e8ca410)

## 2. Google Cloud Build

The GitHub repository was connected to Google Cloud Build to enable continuous deployment.

- Repository: https://github.com/GoldDust325/FormData
- Branch: `master`
- Build method: Google Cloud Buildpacks
- Build status: Successful
- Initial build duration: 2 minutes, 11 seconds

**Screenshot: Successful Cloud Build**

![Successful Cloud Build](https://github.com/user-attachments/assets/7e8e6428-c555-4fcc-97dc-eb7667eed00e)

## 3. Google Cloud Run Deployment

The application was successfully deployed to Google Cloud Run using the following configuration:

| Setting | Configuration |
|---|---|
| Google Cloud Project | cs651-labn3 |
| Service Name | formdata-n3-1 |
| Region | us-west1 (Oregon) |
| Authentication | Allow public access |
| Billing | Request-based |
| Minimum Instances | 0 |
| Maximum Instances | 1 |
| Deployment Source | GitHub |

**Live Application:**

https://formdata-n3-1-496118978198.us-west1.run.app/

**Screenshot: Cloud Run Service**

![Successful Cloud Run](https://github.com/user-attachments/assets/e7660294-ee50-416d-bc4f-aa1efc18912f)

**Screenshot: Deployed Application**

![Deployed Application](https://github.com/user-attachments/assets/464ed612-a613-4c99-b530-f9b3fb545434)

## 4. Cloud Application Testing

The deployed application was tested using the New Customer Form.

Test information:

- Name: Cloud Test
- Email: [cloudtest@example.com](mailto:cloudtest@example.com)

The application successfully returned the submitted name and email, confirming that Express processed the request in Google Cloud Run.

**Screenshot: Cloud Form Submission Result**

![Cloud Form Submission Results](https://github.com/user-attachments/assets/7246236f-d668-4904-bcec-e83520575004)


## 5. GitHub Contributions

GitHub Insights → Contributors is used to track individual code contributions, including commits, lines added, and lines removed.

[[View GitHub Contributors](https://github.com/GoldDust325/FormData/graphs/contributors)](https://github.com/GoldDust325/FormData/graphs/contributors)

**Screenshot: GitHub Contributors Graph**

![Contributors N3 1](https://github.com/user-attachments/assets/8f601d52-7763-40d9-aaac-3c609525f02c)

## 6. Starting and Stopping the Application

**Local Development**

Start the application with `npm start`.

Stop the application by pressing `Ctrl + C` in the WebStorm terminal.

**Google Cloud Run**

Cloud Run automatically scales down to zero instances when the application is idle, based on the configured minimum instance count of zero.

Scaling to zero does not disable the public endpoint