# Home

Welcome to the WDCC Esports Club Project Wiki! Here, you'll find all the essential information to get you familiar with the Esports Club project, repository & workflows, and some handy developer resources.


# Project Goals

The WDCC Esports Club project aims to create a website for the Auckland University Esports Club. The club fosters a community for university students who play games, supporting over 1500+ active members. The project requirements include:

### Membership System (High Priority)
- Users can register for membership to the club via the website.
- Membership status will be automatically checked during event registration.
- Non-members will be required to pay an entry fee to participate in events (depending on configuration).

### Tournament Management (High Priority)
- A centralized tournament platform where all events are listed.
- Users must sign up to participate in events.
- Tournament organizers can verify registered participants without manual checking.
- Tournament organizers can easily edit, create, and delete past, current, or upcoming events.
- Bracket generation systems, with considerations for games requiring unique structures (e.g., TFT with 8 players per match).

### Event Scheduling & Calendar
- A calendar system where users can view upcoming and past events.
- Users can sign up for future events through the platform.

### Website Pages & Content
- Information about the club & events (sponsors, etc.).
- Event page listing past and upcoming events, including relevant details.
- Display Twitch channel if it is live.
- Show previous, current, and upcoming events (prizes, teams, bracket, game, etc.).

### Administrative Features
- Admin panel to manage membership signups, tournament registrations & information, website content, and payments.
- Automated verification of membership status upon event registration.
- Check if players are signed up for events / manually add players if online registration fails (emergency cases).

#### Possible Additional Features
- Allow users to create accounts to see tournament history, placements, etc.
- QR code scan-in for events.


# Tech Stack

The project utilizes modern web development technologies to ensure scalability, security, and performance. The primary tech stack includes:

<html>
<body>
<!--StartFragment--><h3>🔧 Tech Stack Overview</h3>

Tech | Purpose
-- | --
Next.js | A React framework for building fast, scalable full-stack applications with server-side rendering and API routes.  
Payload CMS | A headless CMS for managing and storing structured content like trips, reports, and gear.  
TailwindCSS | A utility-first CSS framework for efficient styling and responsive design.  
Docker |  A containerization platform that simplifies application deployment and scaling. 
TypeScript | A statically typed superset of JavaScript that enhances code reliability and developer productivity.  
ESLint + Prettier | Tools for enforcing code quality, consistency, and automatic formatting. 
Drizzle ORM | A lightweight TypeScript ORM for writing type-safe SQL and managing database schemas.
Neon (PostgreSQL) | A serverless, scalable cloud-hosted PostgreSQL database optimized for modern web applications.


</body>
</html>

# Team

These are the developers for the 2025 AUCC x WDCC Project.

| Member                    | Role|
| :------------------------ | :----------------------------------------------- |
| Chanasit (Ashton) Jitsawatpaiboon      | Tech Lead                           |
| Anton Garay               | Placeholder                                      |

