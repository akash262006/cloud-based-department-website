# Proposed architecture

Client browser (computer / mobile)
        |
        | HTTP / HTTPS
        v
Cloud network / security rules
        |
        v
Ubuntu Linux Virtual Machine
        |
        v
Nginx web server
        |
        +-- index.html
        +-- style.css
        +-- static images / assets

The current repository contains a local static prototype. The VM, cloud network, Nginx host and remote-client path above are a proposed deployment architecture, not a deployed environment.
