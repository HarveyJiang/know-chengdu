name: Cloudflare Pages / Deployment Guide

# Know Chengdu Domain: cd.2020224.xyz

## Configuration Steps:
1. Frontend hosted via Next.js output / Cloudflare Pages.
2. Backend API hosted on OCI / VPS with Docker Compose, mapped to backend route.
3. DNS settings in Cloudflare dashboard pointing `cd.2020224.xyz` to the server IP / Workers route.
