# CodeJobs – IT Recruitment Platform

A web platform that connects IT professionals with employers. Team project for the *Web Technologies* course (2025).

## What it does

The platform has two types of users:

- **Candidates** create an account and a professional profile (skills, years of experience, employment type, preferred work format, LinkedIn), search for jobs and view the details of each listing.
- **Employers** post job listings with a description, required skills, experience level, employment type, work format and salary range.

There are also pages for login and registration, "How it works", "About", contact, terms and the privacy policy.

## Tech stack

- **ASP.NET MVC (C#, .NET 8)** with Razor views
- **Bootstrap 5** for the responsive interface
- HTML, CSS, JavaScript

## Repository structure

```
CodeJobs/   # the ASP.NET MVC project (controllers, views, configuration)
ui/         # interface pages: job list, job details, profiles, forms, authentication
```

The pages in `ui/` contain Razor syntax (`@Model`) and are the interface templates for the application's views.

## Analysis and design

Before implementation, the system was modeled with UML diagrams: use case, sequence, collaboration, class, state, activity, component and deployment.

## Running locally

You need the .NET 8 SDK.

```bash
cd CodeJobs
dotnet run
```

The interface pages in `ui/` can be opened directly in a browser.
