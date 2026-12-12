ETALE INITIATIVE — WEBSITE

This is the refreshed Etale Initiative website. It uses the Etale logo supplied for the project and real photographic images hosted by Unsplash (not AI-generated images).

RUN ON WINDOWS
1. Extract this ZIP file.
2. Open the extracted folder.
3. In the folder address bar, type cmd and press Enter.
4. Run:
   py -m pip install -r requirements.txt
5. Then run:
   py app.py
6. Open this address in your browser:
   http://127.0.0.1:5000

The website is a public-facing information website. The Apply button opens the Etale Google Form.
No certificate verification section or certificate database is included.

IMPORTANT
- The application deadline and course dates are shown as supplied: deadline 20 December 2026; start 28 December 2026.
- To update these later, edit templates/programs.html and templates/index.html.
- The logo is in static/images/etale-logo.png.
- Photos load from Unsplash, so an internet connection is needed to display them.
- For public hosting, use a production WSGI server and set debug=False.
