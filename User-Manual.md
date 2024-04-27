## Installation

### 1. Accessing the Application:
- To use the application, navigate to https://skippy-swart.vercel.app/

### 2. Installation Dependencies:
- Before running the application, make sure you have the necessary dependencies installed. You can install them using npm (Node Package Manager) by running the following command in your terminal:
npm install @headlessui/react cloudinary jsonwebtoken @types/jsonwebtoken graphql-request next-auth

csharp
Copy code

### 3. Development Setup: 
- Initialize the GrafBase SDK configuration by running:
npx grafbase init -- --config-format

bash
Copy code

### 4. Development Environment:
- To start the application in development mode, run the following command:
npx grafbase@0.25 dev

vbnet
Copy code

### 5. Building the Application:
- Once development is complete and you're ready to deploy the application, build it using the following command:
npm run build

sql
Copy code

### 6. Running the Application:
- After building, start the application in development mode using:
npm run dev

vbnet
Copy code

## Use Instructions

### 1. Login:
- Navigate to the top right corner of the page.
- Click on the "Login" button.
- You will be redirected to the Google login page.

![Alt text for the image](https://private-user-images.githubusercontent.com/145172249/326160045-fbecf30e-7ac3-47a8-9264-e2e0ece6de61.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MTQyMDA1MDEsIm5iZiI6MTcxNDIwMDIwMSwicGF0aCI6Ii8xNDUxNzIyNDkvMzI2MTYwMDQ1LWZiZWNmMzBlLTdhYzMtNDdhOC05MjY0LWUyZTBlY2U2ZGU2MS5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQwNDI3JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MDQyN1QwNjQzMjFaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT01MjQ3NTMwYzE3Mjg3ZTc3N2VlOGM3M2MzZjRkNzZjZjQ2ZTZlZjQ1MmRmOTM3ZmM5Mjg1NWMxZjk5MzdhMDUwJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZhY3Rvcl9pZD0wJmtleV9pZD0wJnJlcG9faWQ9MCJ9.XuiHK1ZVXrKlxd75jWawAMebGVKzxIS7uIOMcSlnEvQ)

- Enter your Google email and password to log in.

![Alt text for the image](https://private-user-images.githubusercontent.com/145172249/326160344-f858931a-4d06-4f09-b93f-0b8538527159.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MTQyMDA1MDEsIm5iZiI6MTcxNDIwMDIwMSwicGF0aCI6Ii8xNDUxNzIyNDkvMzI2MTYwMzQ0LWY4NTg5MzFhLTRkMDYtNGYwOS1iOTNmLTBiODUzODUyNzE1OS5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQwNDI3JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MDQyN1QwNjQzMjFaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT04YmNjMmQ0OTdhNDcyMzZmODVlYmVkM2U5ZGU3Y2U1OTU3YThlZWFjMTA3Zjk0MjNiMjIzMmM4Y2E0NmM1YmNhJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZhY3Rvcl9pZD0wJmtleV9pZD0wJnJlcG9faWQ9MCJ9.ZbHIaHPxQd4p6e084pRZtPlcy8fa6f4Qc8TlFa_BOao)

- After providing your credentials, click "Sign in" or press "Enter".
- After successful authentication, you will be redirected back to the application interface, logged in and ready to use the features.

### 2. Homepage:


#### Welcome to Skippy, your platform for showcasing and exploring development projects!
- **Browsing Projects**:
- **Explore by Category**:


![Alt text for the image](https://private-user-images.githubusercontent.com/145172249/326160771-9ceaa85b-a81b-4aa7-85df-690aff74737a.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MTQyMDA5NTMsIm5iZiI6MTcxNDIwMDY1MywicGF0aCI6Ii8xNDUxNzIyNDkvMzI2MTYwNzcxLTljZWFhODViLWE4MWItNGFhNy04NWRmLTY5MGFmZjc0NzM3YS5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQwNDI3JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MDQyN1QwNjUwNTNaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT00MjFjZWI0N2E4ZWQ3YTgzYjNhYzgzNzYwNzg2Zjk3YjA3Y2RkMjdhZjQ4NTNkNTEyMThmMGJkOTU3M2FjZWRkJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZhY3Rvcl9pZD0wJmtleV9pZD0wJnJlcG9faWQ9MCJ9.vdbTeR-ZS9AgED2ezMF-E-bhqPTkstL-nd9wepd_cII)

On the homepage, you'll likely see a section dedicated to browsing projects. This section might be categorized by development area (frontend, backend, mobile, etc.) or by project type. Click on the category that interests you to see relevant projects.
- **Search by Keyword**: If you're looking for something specific, utilize the search bar (usually located at the top of the page) to find projects by keyword. Enter a relevant term like "JavaScript animation" or "UX design portfolio" and hit enter to see matching projects.

- **Finding Developers**:
- **Developer Directory**: Skippy might offer a directory where companies can search for developers based on specific skills or experience. Explore this section (usually labelled "Developers" or "Find Talent") to locate potential hires.
- **Browse Portfolios**: Get a feel for a developer's work style and expertise by browsing developer portfolios directly on the platform.

- **Posting Opportunities (For Businesses/Freelancers)**:
- **Job Openings**: If you're a company seeking development talent, Skippy might allow you to post job openings. Look for a button or link labelled "Post a Job" or "Hire Developers".
- **Freelance Projects**: Do you have a freelance development project? Some platforms might allow you to post project details to attract qualified freelancers. Look for a section like "Post a Project" or "Freelance Work".

## Creating Your Profile (For Developers/Designers):

- **Sign Up/Login**: Locate the sign-up or login button, usually in the top right corner of the homepage. Follow the prompts to create an account or log in to your existing profile.

- **Build Your Profile**: Once logged in, navigate to your profile settings. This is where you can add details like your name, a professional summary, your areas of expertise, and a link to your website or portfolio (if applicable).

- **Upload Projects**: 

![Alt text for the image](https://private-user-images.githubusercontent.com/145172249/326160166-1b659398-aee7-42f5-9d3a-783fdb9c9af4.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MTQyMDA5NTMsIm5iZiI6MTcxNDIwMDY1MywicGF0aCI6Ii8xNDUxNzIyNDkvMzI2MTYwMTY2LTFiNjU5Mzk4LWFlZTctNDJmNS05ZDNhLTc4M2ZkYjljOWFmNC5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQwNDI3JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MDQyN1QwNjUwNTNaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT02YTAwYjk3YzljODA0OWIxN2Y4NGRjYTFkNjUyYWIyYWM5M2ZiNTFmMWNlZjlmZGNiY2YyMzZjNjQxYmI1NTU1JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZhY3Rvcl9pZD0wJmtleV9pZD0wJnJlcG9faWQ9MCJ9.svjj6Ex6Jj7Dfn7Q94L2spfaxtdWaVkPz9FIi1dvGQ4)


Skippy likely has a dedicated section for uploading your development projects. This section might be named "Projects," "Portfolio," or something similar. Follow the platform's instructions on adding project descriptions, screenshots, and any relevant links.

## Viewing a User Profile

- **Profile Picture (Optional)**: A photo that represents the user professionally.
- **Name**: The user's full name.



![Alt text for the image](https://private-user-images.githubusercontent.com/145172249/326160227-dde018ec-4163-4452-ad6e-7f6527498f63.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MTQyMDA1MDEsIm5iZiI6MTcxNDIwMDIwMSwicGF0aCI6Ii8xNDUxNzIyNDkvMzI2MTYwMjI3LWRkZTAxOGVjLTQxNjMtNDQ1Mi1hZDZlLTdmNjUyNzQ5OGY2My5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQwNDI3JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MDQyN1QwNjQzMjFaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1kMzM1YWQ1MGViODQ4NmVjMWY4NjQwMzJjNzAxYzdhMDI4MzAwYWE0MDJhM2E4MDI2MDI0MzUzMWZjOTcxNWUyJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZhY3Rvcl9pZD0wJmtleV9pZD0wJnJlcG9faWQ9MCJ9.Nfamj5lBLTTVrgn3CImGyOQtywAzF7D4c6SanG94JhI)


- **Title/Position (Optional)**: The user's current job title or position.
- **About Me**: A professional summary written by the user to highlight their skills, experience, and career goals.
- **Contact Information (Optional)**: The user's contact details, such as email address, website link, or links to social media profiles (if they choose to include them).
- **Expertise**: A list of the user's areas of expertise (e.g., frontend development, UI/UX design) with relevant skills and technologies.

### Projects Section:

- **Project List**: This section displays a list of the user's projects. The most recent project is usually positioned at the top. 

![](https://private-user-images.githubusercontent.com/145172249/326161425-13572efc-feb8-49ff-b739-de67262e64a1.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MTQyMDE3NzUsIm5iZiI6MTcxNDIwMTQ3NSwicGF0aCI6Ii8xNDUxNzIyNDkvMzI2MTYxNDI1LTEzNTcyZWZjLWZlYjgtNDlmZi1iNzM5LWRlNjcyNjJlNjRhMS5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQwNDI3JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MDQyN1QwNzA0MzVaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT01MGYzZGE1NmIyZjgxYmQ0Yjg2ZGYyNzRhMGQ5OWI4YzU3NmEwNTMwOWI0N2JhMzAwODY0NmQ2OTY2N2U0MzYzJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZhY3Rvcl9pZD0wJmtleV9pZD0wJnJlcG9faWQ9MCJ9.yrWGmjx-BDiryVv82995g9PF3RY3Y2h5okT-t2W4a2E)
- **Project Previews**: Each project might be represented by a title, a short description, and a thumbnail image (if available).
![](https://private-user-images.githubusercontent.com/145172249/326161493-c877750c-cd63-4700-bba2-82ceef2ce8e1.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MTQyMDE4NTgsIm5iZiI6MTcxNDIwMTU1OCwicGF0aCI6Ii8xNDUxNzIyNDkvMzI2MTYxNDkzLWM4Nzc3NTBjLWNkNjMtNDcwMC1iYmEyLTgyY2VlZjJjZThlMS5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQwNDI3JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MDQyN1QwNzA1NThaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT0wZjIyNGViN2EwYjI1MDc3MmFhODRlOGI5Yzc3NDdmYTZjMDgzOWM1Zjc4NjZiMmY0ZGVhYWQ5NzlmYjg2YzViJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZhY3Rvcl9pZD0wJmtleV9pZD0wJnJlcG9faWQ9MCJ9.oTqvLFi05LvtG9bBr-BSDEtiFlLBvgeKmFu9_uGXw0M) 


###You can read more about the tech stack in @ ![README](https://github.com/piyushthepandey/Skippy) Thank you! 
