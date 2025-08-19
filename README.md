# Sliding Hamburger Menu

A responsive sliding hamburger menu implementation using vanilla HTML, CSS, and JavaScript. This project demonstrates a smooth off-canvas navigation menu that slides in from the left side of the screen.

## Features

- **Smooth Animation**: CSS transitions for smooth sliding effect
- **Responsive Design**: Works on all screen sizes
- **Overlay Effect**: Semi-transparent overlay when menu is open
- **Multiple Close Options**: Close menu via close button or clicking overlay
- **Vanilla JavaScript**: No dependencies required
- **Clean Design**: Modern, minimalist styling

## Demo

The menu includes:
- Hamburger button (☰) to open the menu
- Side navigation panel that slides in from the left
- Close button (×) inside the menu
- Clickable overlay to close the menu
- Sample navigation links (Home, About, Services, Contact)

## File Structure

```
sliding_hamburger_menu/
├── index.html          # Main HTML structure
├── styles.css          # CSS styling and animations
├── menu.js            # JavaScript functionality
└── README.md          # This file
```

## How It Works

### HTML Structure
- `header`: Contains the hamburger button and app title
- `nav#side-menu`: The sliding menu panel
- `div#overlay`: Semi-transparent overlay
- `main`: Main content area

### CSS Features
- **Transform-based Animation**: Uses `left` property transition for smooth sliding
- **Fixed Positioning**: Menu stays in place during scroll
- **Z-index Layering**: Proper stacking of menu and overlay
- **Responsive Layout**: Flexible design that adapts to different screen sizes

### JavaScript Functionality
- Event listeners for hamburger button, close button, and overlay
- Toggle classes to show/hide menu and overlay
- Clean, readable code with no dependencies

## Usage

1. **Clone or Download**: Get the project files
2. **Open**: Open `index.html` in any modern web browser
3. **Interact**: Click the hamburger menu (☰) to open the navigation
4. **Close**: Click the × button or click outside the menu to close

## Customization

### Styling
Edit `styles.css` to customize:
- **Menu Width**: Change `width: 250px` in `.side-menu`
- **Colors**: Modify background colors, text colors
- **Animation Speed**: Adjust `transition: left 0.3s ease`
- **Overlay Opacity**: Change `rgba(0,0,0,0.3)` in `.overlay`

### Menu Items
Edit `index.html` to:
- Add/remove navigation links
- Change menu content
- Modify the header title

### Behavior
Edit `menu.js` to:
- Add custom animations
- Implement different close behaviors
- Add navigation functionality

## Browser Support

- ✅ Chrome (all versions)
- ✅ Firefox (all versions)
- ✅ Safari (all versions)
- ✅ Edge (all versions)
- ✅ Internet Explorer 11+

## Technical Details

### Animation Implementation
```css
.side-menu {
  left: -250px; /* Hidden state */
  transition: left 0.3s ease;
}

.side-menu.open {
  left: 0; /* Visible state */
}
```

### JavaScript Event Handling
```javascript
// Open menu
hamburger.addEventListener('click', () => {
  sideMenu.classList.add('open');
  overlay.classList.add('active');
});

// Close menu (multiple methods)
closeBtn.addEventListener('click', closeMenu);
overlay.addEventListener('click', closeMenu);
```

## Performance

- **Lightweight**: No external dependencies
- **Fast Loading**: Minimal CSS and JavaScript
- **Smooth Animation**: Hardware-accelerated CSS transitions
- **Memory Efficient**: Clean event handling without memory leaks

## License

This project is open source and available under the [MIT License](https://opensource.org/licenses/MIT).

## Contributing

Feel free to fork this project and submit pull requests for any improvements:
- Enhanced animations
- Additional menu styles
- Mobile optimizations
- Accessibility improvements

## Credits

Created as a demonstration of modern web development techniques using vanilla HTML, CSS, and JavaScript.
