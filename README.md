# Instagram Landing Page Clone

A responsive recreation of the Instagram landing page (login/signup) and mock feed interface using only semantic HTML, custom CSS variables, Flexbox, CSS Grid, and client-side JavaScript.

## Features

### 1. Dual-State View
*   **Logged-Out Landing Page**: Recreates the classic desktop login layout with a cross-fading phone mockup slideshow on the left and form card inputs on the right.
*   **Logged-In Feed Page**: Automatically transitions to a mock Instagram web feed upon clicking "Log In". Contains top and bottom mobile navigation bars, desktop sidebar navigation, a horizontal stories scrollbar, posts, and a suggestions sidebar.

### 2. User Interactions
*   **Active Floating Labels**: Custom CSS floating labels on input fields that animate upwards on focus or input.
*   **Theme Switcher**: Seamless toggling between **Light Mode** and **Dark Mode** via a floating control button. Saves theme state persistently in local storage.
*   **Password Toggle**: Show/Hide toggle button for password visibility.
*   **Double-Click to Like**: Double-tapping post images triggers a scale-up heart animation and increments the like count.
*   **Comments Posting**: Live form to post comments under individual feed posts.
*   **Bookmark Toggle**: Toggle bookmarks on individual posts.

### 3. Bezel-less Smartphone preview (Pure CSS)
*   The phone preview mockup is constructed entirely using CSS vector shadows, outlines, and border-radii, including an animated speaker notch (Dynamic Island), removing any dependencies on image assets for the phone frame.

### 4. Media Queries & Responsiveness
*   Supports resolutions from 360px mobile viewports to widescreen desktops.
*   Converts vertical side navigations on tablet/desktop into top-and-bottom bar layouts on mobile screens under 768px.
*   Hides the preview phone mockup and suggestions sidebar on mobile to prioritize main feed cards.

## How to Run Locally

You can serve the directory using Python's built-in server or any static file hosting tool:

```bash
# Start server
python -m http.server 8000
```

Then open your browser and navigate to:
[http://localhost:8000](http://localhost:8000)
"# WTH_5" 
