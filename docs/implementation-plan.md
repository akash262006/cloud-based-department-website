# Implementation plan

## Website pages / sections
1. Home — department identity and main navigation.
2. Department — overview and academic focus.
3. Faculty — sample profile cards (placeholders).
4. Courses — representative course categories.
5. Laboratories — laboratory descriptions and image placeholders.
6. Activities — sample event announcements.

## Proposed VM deployment
- OS: Ubuntu Server LTS
- Compute: small VM (for example, 1 vCPU and 1–2 GB RAM, subject to platform availability)
- Web server: Nginx
- Application: HTML5 and CSS3 static website
- Network: HTTP/HTTPS for browser access; SSH restricted to authorized administration clients
- Storage: VM disk for website files

## Verification plan
- Check that each navigation link opens the correct section.
- Confirm that images and static assets load.
- Open the website from a second authorized computer after deployment.
- Edit an approved page on the VM and refresh the remote browser to verify updated content.

## Current status
The local prototype and documentation are included in this repository. Cloud VM provisioning and live remote access have not been performed.
