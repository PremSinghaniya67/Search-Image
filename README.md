Sign Up or Log In to Unsplash
Navigate to the Developer "Applications" Dashboard ->under your profile menu or directly via the Unsplash Developers section
Click “New Application” (or "Register a new application").
Locate Your Access Key (and Secret Key)
    After creating the app, go to its details page.
    Scroll down to the "Keys" section.
For Unsplash API calls (like searching photos), include the Access Key in the HTTP header:

ex-> GET https://api.unsplash.com/search/photos?query=dogs
Authorization: Client-ID YOUR_ACCESS_KEY

Documentation ->
    Unsplash JSON API documentation at their official site.