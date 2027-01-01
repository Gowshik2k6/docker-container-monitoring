# Lightweight, pinned official Nginx base image.
FROM nginx:1.27-alpine

# Copy the custom landing page into Nginx's default web root.
COPY index.html /usr/share/nginx/html/index.html

# Document the port Nginx listens on inside the container.
EXPOSE 80

# Run Nginx in the foreground (required for Docker containers).
CMD ["nginx", "-g", "daemon off;"]
