# Krish Portfolio

A personal portfolio website with:

- Home, About Me, Skills, Projects, Resume, and Contact sections
- Smooth scrolling navigation
- Project filtering by category
- Dark/light theme toggle
- Downloadable resume button
- PHP contact form handling
- MySQL message storage

## Structure

- `index.html` - main portfolio page
- `assets/css/styles.css` - styling and animations
- `assets/js/main.js` - theme, filter, mobile nav, reveal effects
- `php/contact.php` - contact form processing
- `php/config.example.php` - sample backend configuration

## Setup

1. Copy `php/config.example.php` to `php/config.php`.
2. Update your MySQL database credentials and email addresses.
3. Serve the project with PHP enabled.
4. Submit the contact form from the website.

## Notes

- `php/contact.php` creates the `contact_messages` table automatically if it does not already exist.
- Replace `assets/resume/Krish-Resume.txt` with your actual PDF resume if needed.
