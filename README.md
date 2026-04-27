# Simple Login Page

A modern, responsive login page built with pure HTML and CSS.

## Features

- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile devices
- **Modern UI**: Clean and professional interface with gradient background
- **Interactive Elements**: Smooth transitions and hover effects
- **Form Validation**: Built-in HTML5 validation for email and password fields
- **User-Friendly**: Includes "Remember me" checkbox and "Forgot Password" link
- **Sign Up Link**: Quick navigation to sign up page

## File Structure

```
geno test/
├── index.html    # Main login page
└── README.md     # This file
```

## How to Use

1. Open `index.html` in any web browser
2. Enter your email address and password
3. Optionally check "Remember me" if you want to stay logged in
4. Click the "Login" button to submit

## Customization

### Change Colors
Edit the gradient colors in the CSS section. Look for:
```css
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
```

### Change Text
Modify the welcome message and labels in the HTML form section.

### Add Backend
To make the login functional, add form submission handling:
```javascript
document.querySelector('form').addEventListener('submit', function(e) {
    e.preventDefault();
    // Add your login logic here
});
```

## Browser Compatibility

- Chrome
- Firefox
- Safari
- Edge
- Opera

## License

Free to use and modify.
