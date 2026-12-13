# Emerald Education Proxy Backend

This repository runs the Wisp WebSocket transport used by the Scramjet browser frontend.

## Deploy to Render

1. Create a GitHub repository named `emerald-education-proxy`.
2. Upload all files in this folder to the repository root.
3. In Render, choose **New + → Blueprint** and select the repository.
   - Alternatively choose **New + → Web Service**, select the repository, and use the Docker runtime.
4. Wait for the first deployment to finish.
5. Test `https://YOUR-RENDER-SERVICE.onrender.com/health`.
6. In Render → Settings → Custom Domains, add `proxy.education.monroecorp.org`.
7. Follow Render's DNS instructions. Do not delete or replace the existing `education.monroecorp.org` Pages records.

## Wisp endpoint

The WebSocket endpoint is:

`wss://proxy.education.monroecorp.org/wisp/`

The health endpoint is:

`https://proxy.education.monroecorp.org/health`

## Important

This repository supplies the Wisp transport only. The Scramjet browser assets, service worker, and client controller must also be wired into the website. The static Pages website does not become a working Scramjet proxy merely by deploying this service.

Do not expose this transport as an unrestricted public service without adding appropriate access controls, abuse monitoring, and usage limits. Do not enable private or loopback destinations.
