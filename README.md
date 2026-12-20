# Cloud-Based Department Website

**Student:** AKASH M. (4MH24CA005)  
**Course:** Cloud Computing (M23BCS505B), V Semester, 2026–27

## Project overview
A static department information portal concept with sections for:
- Department overview
- Faculty profiles (sample placeholders)
- Courses
- Laboratories
- Activities and announcements

## Repository contents
- `website/index.html` — single-page website prototype and navigation
- `website/style.css` — responsive styling
- `docs/architecture.md` — proposed cloud deployment architecture
- `docs/implementation-plan.md` — VM and web-server deployment plan

## Run locally (optional)
Open `website/index.html` in a browser. No database or build tools are required.

## Proposed cloud deployment (not performed)
The report describes a proposed deployment on an Ubuntu virtual machine with Nginx. VM provisioning, network configuration, public access and remote-client testing have **not** been carried out for this submission. Do not treat the illustrative report figures as live deployment evidence.

## Data note
Faculty names, activity dates and department details in the prototype are placeholders. Replace them only with approved information before public use.

## Suggested future deployment
1. Provision an Ubuntu VM on an approved cloud or OpenStack environment.
2. Configure network access and restrict SSH/HTTP rules appropriately.
3. Install Nginx and copy the `website` folder to the web root.
4. Verify all navigation links and images from an authorized remote client.
5. Update a page on the VM and confirm the revised content from another computer.
