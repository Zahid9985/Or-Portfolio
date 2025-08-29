# My Portfolio Website

A modern, responsive portfolio website built with HTML, CSS, and JavaScript. This template is designed to showcase your skills, projects, and professional information in an attractive and user-friendly way.

## Features

- ✨ **Modern Design**: Clean and professional layout with smooth animations
- 📱 **Fully Responsive**: Works perfectly on desktop, tablet, and mobile devices
- 🎨 **Customizable**: Easy to modify colors, content, and styling
- ⚡ **Fast Loading**: Optimized for performance
- 🔍 **SEO Friendly**: Proper HTML structure and meta tags
- 📧 **Contact Form**: Functional contact form with validation
- 🎯 **Smooth Scrolling**: Enhanced user experience with smooth navigation

## File Structure

```
My Portfolio/
├── index.html          # Main HTML file
├── style.css           # CSS styles
├── script.js           # JavaScript functionality
└── README.md           # This file
```

## How to Customize

### 1. Personal Information

Edit the following sections in `index.html`:

#### Hero Section
```html
<h1 class="hero-title">Hi, I'm <span class="highlight">Your Name</span></h1>
<p class="hero-subtitle">Web Developer & Designer</p>
<p class="hero-description">
    I create beautiful, functional, and user-friendly websites that help businesses grow and succeed in the digital world.
</p>
```

#### About Section
```html
<p>
    I'm a passionate web developer with a strong foundation in modern web technologies. 
    I love creating innovative solutions and bringing creative ideas to life through code.
</p>
```

#### Contact Information
```html
<div class="contact-item">
    <i class="fas fa-envelope"></i>
    <span>your.email@example.com</span>
</div>
<div class="contact-item">
    <i class="fas fa-phone"></i>
    <span>+1 234 567 890</span>
</div>
<div class="contact-item">
    <i class="fas fa-map-marker-alt"></i>
    <span>Your City, Country</span>
</div>
```

### 2. Add Your Photo

Replace the profile placeholder in the hero section:

```html
<div class="hero-image">
    <img src="path/to/your/photo.jpg" alt="Your Name" class="profile-image">
</div>
```

Add this CSS to `style.css`:
```css
.profile-image {
    width: 300px;
    height: 300px;
    border-radius: 50%;
    object-fit: cover;
    border: 4px solid rgba(255, 255, 255, 0.3);
}
```

### 3. Update Skills

Modify the skills section in `index.html`:

```html
<div class="skill-item">
    <span class="skill-name">Your Skill</span>
    <div class="skill-bar">
        <div class="skill-progress" style="width: 85%"></div>
    </div>
</div>
```

### 4. Add Your Projects

Replace the project placeholders with your actual projects:

```html
<div class="project-card">
    <div class="project-image">
        <img src="path/to/project-image.jpg" alt="Project Name">
    </div>
    <div class="project-content">
        <h3>Your Project Name</h3>
        <p>Description of your project and what technologies you used.</p>
        <div class="project-tech">
            <span>HTML</span>
            <span>CSS</span>
            <span>JavaScript</span>
        </div>
        <div class="project-links">
            <a href="live-demo-url" class="btn btn-small">Live Demo</a>
            <a href="github-url" class="btn btn-small btn-outline">GitHub</a>
        </div>
    </div>
</div>
```

### 5. Customize Colors

Modify the color scheme in `style.css`:

```css
:root {
    --primary-color: #2563eb;
    --secondary-color: #fbbf24;
    --gradient-start: #667eea;
    --gradient-end: #764ba2;
    --text-dark: #1f2937;
    --text-light: #6b7280;
    --bg-light: #f8fafc;
}
```

### 6. Update Social Links

Edit the social media links in the contact section:

```html
<div class="social-links">
    <a href="your-github-url" class="social-link"><i class="fab fa-github"></i></a>
    <a href="your-linkedin-url" class="social-link"><i class="fab fa-linkedin"></i></a>
    <a href="your-twitter-url" class="social-link"><i class="fab fa-twitter"></i></a>
    <a href="your-instagram-url" class="social-link"><i class="fab fa-instagram"></i></a>
</div>
```

### 7. Update Statistics

Modify the statistics in the about section:

```html
<div class="stat">
    <h3>5+</h3>
    <p>Years Experience</p>
</div>
<div class="stat">
    <h3>50+</h3>
    <p>Projects Completed</p>
</div>
<div class="stat">
    <h3>30+</h3>
    <p>Happy Clients</p>
</div>
```

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Performance Tips

1. **Optimize Images**: Compress your images before adding them to the project
2. **Use WebP Format**: Convert images to WebP for better compression
3. **Minify CSS/JS**: Minify your CSS and JavaScript files for production
4. **Enable Gzip**: Enable Gzip compression on your web server

## Deployment

You can deploy this portfolio to various platforms:

- **GitHub Pages**: Free hosting for static websites
- **Netlify**: Easy deployment with drag-and-drop
- **Vercel**: Fast deployment with automatic builds
- **Firebase Hosting**: Google's hosting solution

## License

This project is open source and available under the [MIT License](LICENSE).

## Support

If you need help customizing your portfolio, feel free to:
- Check the comments in the code files
- Modify the CSS variables for easy color changes
- Use browser developer tools to experiment with styles

## Credits

- Fonts: [Google Fonts - Poppins](https://fonts.google.com/specimen/Poppins)
- Icons: [Font Awesome](https://fontawesome.com/)
- Design Inspiration: Modern web design principles

---

**Happy coding! 🚀** 