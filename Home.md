A WordPress site with modular components:

## Frontend
- Homepage
- Article
- Section
- Static Page
- Video
- Breaking News
  - pages open a [socket connection (or fallback)](https://github.com/Automattic/engine.io) to server to listen for new content & emergency banners
- Photo Gallery
- Continuous Scroll
  - absolutely make sure [[first page loads first|Page Load Order]], but make background requests for next few pages to pre-load (use [prefetch](https://medium.com/@luisvieira_gmr/html5-prefetch-1e54f6dda15d) where appropriate?)

## Backend
- [[Search Engine]]
  - design inspired by OS X Spotlight
  - fast and relevant results from posts, videos, images etc.
- Related Content
  - could be in a series of related posts
  - or based on category (News, Sports, etc.)
  - or based on tags
- Articles
  - Priority/Importance
- Analytics
- Twitter Feed
- Sports Feed & stats
  - app/mobile site for editors to easily update scores etc in realtime or on location
- [[YouTube Videos|YouTube Video Indexer]]
  - database of videos updated whenever we upload a new YouTube video (with title, URL, description pulled from YouTube API)
- Comments
  - Anonymous and Facebook
- Images
  - tags?
- Videos
- Snippets
- Home/Section Management
- Production Management
  - Articles
    - Edit Stages
    - Contact Info (for photos, interviews)
    - Photo Management
    - Assets (interview transcripts, audio files)
    - Social Media Scheduling (via Hootsuite)
  - Photos
  - Accounts
    - Roles (Section editor, photo editor, web editor, etc)
  - Volunteers
    - Assignments

## General
- Responsive Design
- Plugin Modularity
- [[AJAX API|API]] for posts, searching, etc.
- Better caching and speed