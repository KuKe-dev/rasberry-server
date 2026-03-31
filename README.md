# My Raspberry Pi Server 

## Why I did this ?

I did this at first because I wanted to host my own servers for free. Although it is a great way to learn about infrastructure and networking, I had to learn about a lot of new stuff like what is a reverse proxy. Also it was an excelent opportunity to use docker, because I had never had the opportunity to use it before.

## How I planned to do it ?

First I research about what I'll need to make it work. I need:

- A way to connect from distance to my server (tailscale)

- A way to compose my servers and their databases (docker compose)

- A way to implement a reverse proxy (nginx)

Something I Knew I was going to do is to open a router port to the outside world.

With this in mind I made the following diagram:

![Diagram](./img/diagram.jpeg)