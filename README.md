# IT Help Desk Ticketing Lab (GLPI)

A hands-on help desk lab built with GLPI, an open-source IT service management platform, running in Docker. I used it to practice the Tier 1 workflow: receiving tickets, categorizing and prioritizing them, troubleshooting, documenting fixes, and closing them out.

## What I built

- GLPI and a MySQL 8 database in Docker Compose, with a health check so GLPI only starts once the database is ready
- Secured the install: removed the demo data, changed the default admin password, and deleted unused default accounts
- Created a technician account (me) and three simulated employee accounts
- Set up ticket categories: Password Reset, Hardware, Software, Network
- Worked five simulated tickets with different types, priorities, and statuses

## Tickets worked

| # | Ticket | Category | Type | Priority | Status |
|---|--------|----------|------|----------|--------|
| 1 | Locked out of account after password change | Password Reset | Incident | Medium | Closed |
| 2 | Office printer not printing | Hardware | Incident | High | Open |
| 3 | New hire laptop and account setup | Software | Request | Medium | Closed |
| 4 | Cannot connect to office Wi-Fi | Network | Incident | High | Open (troubleshooting logged) |
| 5 | Install Microsoft Office on work laptop | Software | Request | Low | Closed |

Each closed ticket has a written solution describing what was done and how it was verified. Open tickets have followup notes showing the steps tried so far and the next step.

## Screenshots

### Solved ticket with documented resolution
![Solved ticket](01-ticket-solved.png)

### Ticket queue
![Ticket queue](02-ticket-queue.png)

### Open ticket with troubleshooting notes
![Open ticket](03-open-ticket.png)

## Skills practiced

- Ticket intake, categorization, and prioritization (urgency and impact)
- Assigning requesters and technicians
- Writing clear troubleshooting notes and resolution summaries
- Following the ticket lifecycle: new, in progress, solved, closed
- Basic user and role administration (technician vs. self-service profiles)
- Securing a new install: default credentials, demo data
- Docker and Docker Compose

## Run it yourself

Requirements: Docker Desktop.

1. Create a `.env` file next to `docker-compose.yml` (it is not committed to this repo):
cd ~/projects/helpdesk-lab
cat > README.md << 'EOF'
# IT Help Desk Ticketing Lab (GLPI)

A hands-on help desk lab built with GLPI, an open-source IT service management platform, running in Docker. I used it to practice the Tier 1 workflow: receiving tickets, categorizing and prioritizing them, troubleshooting, documenting fixes, and closing them out.

## What I built

- GLPI and a MySQL 8 database in Docker Compose, with a health check so GLPI only starts once the database is ready
- Secured the install: removed the demo data, changed the default admin password, and deleted unused default accounts
- Created a technician account (me) and three simulated employee accounts
- Set up ticket categories: Password Reset, Hardware, Software, Network
- Worked five simulated tickets with different types, priorities, and statuses

## Tickets worked

| # | Ticket | Category | Type | Priority | Status |
|---|--------|----------|------|----------|--------|
| 1 | Locked out of account after password change | Password Reset | Incident | Medium | Closed |
| 2 | Office printer not printing | Hardware | Incident | High | Open |
| 3 | New hire laptop and account setup | Software | Request | Medium | Closed |
| 4 | Cannot connect to office Wi-Fi | Network | Incident | High | Open (troubleshooting logged) |
| 5 | Install Microsoft Office on work laptop | Software | Request | Low | Closed |

Each closed ticket has a written solution describing what was done and how it was verified. Open tickets have followup notes showing the steps tried so far and the next step.

## Screenshots

### Solved ticket with documented resolution
![Solved ticket](01-ticket-solved.png)

### Ticket queue
![Ticket queue](02-ticket-queue.png)

### Open ticket with troubleshooting notes
![Open ticket](03-open-ticket.png)

## Skills practiced

- Ticket intake, categorization, and prioritization (urgency and impact)
- Assigning requesters and technicians
- Writing clear troubleshooting notes and resolution summaries
- Following the ticket lifecycle: new, in progress, solved, closed
- Basic user and role administration (technician vs. self-service profiles)
- Securing a new install: default credentials, demo data
- Docker and Docker Compose

## Run it yourself

Requirements: Docker Desktop.

1. Create a .env file next to docker-compose.yml (it is not committed to this repo) with these values:

    GLPI_DB_HOST=db
    GLPI_DB_PORT=3306
    GLPI_DB_NAME=glpi
    GLPI_DB_USER=glpi
    GLPI_DB_PASSWORD=choose-a-strong-password

2. Start the stack with: docker compose up -d

3. Open http://localhost:8080, sign in with the GLPI default admin account, and change its password right away.

Stop with: docker compose stop. Do not run docker compose down -v unless you want to delete all ticket data.

## Notes

All users, tickets, and scenarios are fictional and created for practice.
