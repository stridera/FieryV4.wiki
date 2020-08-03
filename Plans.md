# Basic Design
- Modern C++17 or C++20 design
- Using Boost Asio to give cross-platform networking/event-driven approach
- Database driven.  All spells, classes, races, world elements, zones, mobs, etc will be loaded from the database.
- Web frontend with API access.
  - Allow access to your characters from the web ui.  Read email.  Get access tokens.
  - Full online building and editing using the web frontend.  (Edit in the ui, saves to database, use API to force reload.)
