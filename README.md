# APEXONE Sales Snapshot

This project provides a static proof‑of‑concept dashboard for the **APEXONE Sales Snapshot**.  
It is intended as an entry point for a highly‑customised sales intelligence tool for the APEXONE brand.  

## Goals

- Offer a clean, professional web interface for searching and viewing contacts in your sales database.  
- Showcase the APEXONE brand with a dark header and footer, a bright blue primary colour, and crisp typography.  
- Provide a placeholder search mechanism to demonstrate how results could be displayed once the tool is integrated with actual data connectors (e.g. Google Drive, Gmail, or Notion).  
- Be responsive: the layout is designed to work on desktop and mobile devices out of the box.

## Structure

- `index.html` – The main HTML document that structures the page and references the CSS and JavaScript files.  
- `style.css` – Styles the header, footer, search interface and results panel.  
- `script.js` – Handles click events for the search button and writes a placeholder message into the results area.  
- `APEXONE_OFFICIAL_LOGOPNG.png` – An official APEXONE logo used in the page header.

## How to Use

This site is a demonstration only. To run it:

1. Open `index.html` in a modern web browser.  
2. Enter a search term in the input field and click **Search**.  
3. The page will display a placeholder message.  
4. To enable real functionality, you must implement API calls to your sales data connectors (Google Drive, Gmail, Notion, etc.), handle authentication, and populate the results container with real contacts.

## Next Steps

To transform this prototype into the fully‑fledged **APEXONE Sales Snapshot** envisioned in the project brief:

1. **Authentication & Connectors:** Obtain and store the user's authentication for Google Drive, Gmail, and Notion via the connectors API in the overall system.  
2. **Backend Services:** Build a server‑side component that can query these connectors for contact information (names, companies, cities, hashtags, etc.).  
3. **Search Logic:** Implement a robust search function that matches on name, company, hashtags and other attributes; include filters for city, region, and tags.  
4. **Email Integration:** Add the ability to compose and send personalised emails (with BCC) to selected contacts.  
5. **Shopping Showcase:** Embed a product showcase page where the latest VIP‑exclusive products can be displayed.  
6. **Responsive Layout:** Test and refine the layout on multiple devices.  
7. **Figma Design:** Translate this design into a full Figma file with interactive states, hover effects, and dark/light modes for review by design teams.

## Disclaimer

This project is a **work in progress** and does not include actual data access or integration at this stage.  
All search results are placeholders.  
Do **not** deploy this prototype publicly until the authentication and data retrieval features have been implemented and security best practices have been reviewed.