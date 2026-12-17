# Official Playwright image: Node + Chromium/Firefox/WebKit + system deps.
# Keep this tag in sync with @playwright/test in package.json.
FROM mcr.microsoft.com/playwright:v1.66.0-noble

# Playwright MCP, preinstalled so agents can drive a browser right away.
RUN npm install -g @playwright/mcp@0.0.87

# Non-root user that ships with the image.
USER pwuser
