## Table of Contents

* [End of Development](#end-of-development)
* [Project Overview & Goals](#project-overview--goals)
* [Live Deployment](#live-deployment)
* [Team Contract](#team-contract)
* [Development Tools](#development-tools)
* [Repositories](#repositories)
* [Planned Features](#planned-features)
* [Future Enhancements](#future-enhancements)
* [Milestones](#milestones)

## End of Development

Club Hale is no longer being developed, and its members have transferred to the Rainbow Gyms project. To learn more, please visit the [Rainbow Gyms homepage](https://rainbow-gyms.github.io/).

## Project Overview & Goals

The Club Hale website is being developed as a final project for the ICS 314 course at UH Mānoa.  

There are over 200 registered independent organizations (RIOs) at UH Mānoa, along with dozens of informal, active student groups. Despite this rich campus life, finding the right organization can be frustrating. Information is scattered across social media accounts, outdated flyers, and static spreadsheets.  

In Hawaiian, *Hale* means "House". As such, the goal of Club Hale is to bridge the gap between students and student organizations. We want to build a central hub that makes it as easy as possible for students to find organizations that suit their interests through a single, interactive, and searchable directory.  

Whether you're looking to build your resume, pick up a new athletic hobby, play music, or simply find your community on campus, this platform ensures you never miss out on what UH Mānoa has to offer.

## Live Deployment

[View our current live deployment of Club Hale](https://club-hale.vercel.app/)

## Team Contract

[View our team contract for the project.](https://docs.google.com/document/d/1fS5tcHksRlbO8yIU4XJ6LrBXXG4JNvAoTTiZZ9OGJS8/edit?usp=sharing)

## Development Tools

The project repository is hosted under our [GitHub Organization](https://github.com/club-hale/) and built using the [nextjs-application-template](https://github.com/ics-software-engineering/nextjs-application-template) created by the UH Manoa Information and Computer Sciences Department. We plan to use the following tools and technologies to develop the Club Hale site:

* [Next.js](https://nextjs.org/) for component-based UI implementation and routing.
* [Vercel](https://vercel.com/) for project deployment and hosting.
* [Neon](https://neon.tech/) for our serverless PostgreSQL backend database.

## Repositories

You can find links to our GitHub repositories below:

* [Club Hale Project Homepage Repository](https://github.com/club-hale/club-hale.github.io)
* [Club Hale Website Repository](https://github.com/club-hale/club-hale)

## Planned Features

Once fully developed, the platform will deliver a seamless experience tailored to students, club leaders, and system administrators.

### 1. Centralized Club Directory

* **Detailed Profiles:** Every club listing includes descriptions, meeting schedules and locations, official website/social links, officer contact details, and photo galleries.
* **Smart Filtering:** Browse beyond basic alphabetical lists. Search and filter organizations by club type or interest category.

### 2. Tailored User Experiences

* **UH ID Authentication:** Secure login using your official UH credentials.
* **Custom Notifications:** Define your personal interest areas in your user profile to get notified whenever a new matching club is added or updated.

### 3. Dedicated Management Tools

* **Club Admin Controls:** Designated club officers can easily manage and update their club’s profile, photos, and meeting details in real time.
* **Super Admin Moderation:** Site administrators oversee platform safety, approve privileges, monitor content appropriateness, and create new interest categories.

## Future Enhancements

After building the site with its foundational features, we may look into adding the following enhancements to our site:

* **RIO Spreadsheet Sync:** Bulk importing and updating of official university club data via CSV integrations.
* **Automated Listing Expirations:** A seasonal renewal system (per semester or academic year) requiring club admins to re-verify active status, ensuring stale listings are automatically pruned.
* **Content Change Alerts:** Automatic notifications sent to Super Admins whenever club details change to maintain site integrity.
* **Student Ratings & Reviews:** Peer feedback to help incoming students gauge club culture and activity levels.

## Milestones

* [Milestone 1](#milestone-1)

### Milestone 1
You can find our landing page and the required mockup pages below. You can access the GitHub Project for Milestone 1 [here](https://github.com/orgs/club-hale/projects/1/views/1).

#### Landing Page

<img src="img\M1\landing-page.png" alt="Club Hale Landing Page" width="400 ">

This page introduces users to our site, quickly providing them with a simple breakdown of our site's purpose, goals, and features.

#### Club Directory Page

<img src="img/M1/club-directory.png" alt="Club Hale Club Directory Page" width="400 ">

This page will display the information for all of the clubs in our database. Users will be able to filter through the clubs by name, keywords, club type, and/or interest category.

#### Club Profile Page

<img src="img\M1\club-admin.png" alt="Club Hale Club Admin Page" width="400">

This is the page that appears when you click on any of the club cards in the directory. In addition to what was already displayed on the card, this page will also provide users with the club's meeting time(s), meeting location(s), contact information, website, and a gallery of pictures uploaded by the club.

#### Site Admin Club Dashboard

<img src="img/M1/super-admin-club.png" alt="Super Admin Club Dashboard" width="400">

On this page, site admins will be able to approve or reject clubs that request to be added to the site.

#### Site Admin Tag Dashboard

<img src="img/M1/super-admin-tags.png" alt="Super Admin Tag Dashboard" width="400">

On this page, site admins will be able to add or remove club types and/or interest categories from the site's database.

#### Site Admin User Dashboard

<img src="img/M1/super-admin-users.png" alt="Super Admin User Dashboard" width="400">

On this page, site admins will be able to manage the account privileges of users. They can give or revoke club admin statuses, or even ban users from using the site.

#### Room for Improvement?

After reflecting on the process we've made during this segment of the project, we believe that we need to make a better effort to adhere to the “commit early and often” principle. We've only been making one commit per issue, and the commit messages don't provide much insight into the process behind the code. We aim to improve the quality and frequency of our code commits as we work towards Milestone 2.


<blockquote>
When I was being trained at my job, their policy was essentially "commit when complete", so I'm used to only commiting my code when I've completed a task or issue. That's a habit that unfortunately found it's way into this project, which is something I intend to work on.
</blockquote>
- Tayten Yau<br>
<em>Member of Club Hale</em>
