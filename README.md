# 🎉 Experiment 1: Online Event Registration & Promotional Portal

## Overview
A fully functional **HTML5-based Event Registration & Promotional Portal** that demonstrates the integration of multimedia content (images, videos, audio) with interactive form elements. This project showcases modern web development practices including responsive design, form validation, and user-friendly interface design.

---

## 📋 Project Details

### Aim
To design and develop an Online Event Registration & Promotional Portal using HTML5 that demonstrates:
- **Media Elements**: Image banners, promotional videos, and background audio
- **Form Elements**: Comprehensive registration form with various input types
- **Interactivity**: Form validation, user feedback, and data handling
- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile devices

### Features

#### 🖼️ Media Elements
- **Event Banner**: Custom promotional image (PNG/JPG/WebP)
- **Promotional Video**: MP4 video player with controls
- **Background Audio**: MP3 audio player with controls

#### 📝 Form Elements
- **Text Inputs**: Full name, phone number
- **Email Input**: With format validation
- **Date Picker**: Event date selection
- **Radio Buttons**: Ticket type selection (Standard, Premium, VIP)
- **Checkboxes**: Multiple track selection (AI, Cloud, Cybersecurity, Web Dev)
- **Dropdown Menu**: Attendee count selection
- **Text Area**: Comments and dietary requirements
- **File Upload**: Resume/CV upload (PDF, DOC, DOCX)
- **Submit Button**: Form submission with validation
- **Reset Button**: Clear form functionality

#### ✨ Advanced Features
- Client-side form validation
- Email format validation with regex
- Required field validation
- Success message on submission
- Form data logging to console
- Fully responsive layout
- Modern gradient styling
- Smooth animations and transitions
- Mobile-first design approach

---

## 📁 Project Files

```
AIWS/
├── event.html                                    # Main HTML5 portal file
├── Screenshot 2026-02-17 093109.png             # Event banner image
├── videoplayback.mp4                            # Promotional video
├── audio.mp3                                    # Background audio
├── README.md                                    # Project documentation
├── EXPERIMENT_DOCUMENTATION.md                  # Comprehensive experiment report
├── QUICK_START.md                              # Quick reference guide
└── BANNER_IMAGE_INSTRUCTIONS.md                # How to customize banner
```

---

## 🚀 Quick Start

### Requirements
- Modern web browser (Chrome, Firefox, Safari, Edge)
- No server-side setup required
- All files in the same directory

### How to Run

1. **Clone the Repository**
   ```bash
   git clone https://github.com/harish-MHG/AIWS-ex1.git
   cd AIWS-ex1
   ```

2. **Open the Portal**
   - Double-click `event.html` 
   - Or right-click → Open with Browser
   - Or use any local server (optional)

3. **Test the Portal**
   - View media elements (banner, video, audio)
   - Fill the registration form
   - Click "Register Now"
   - Check success message
   - Open browser console (F12) to see form data

---

## 💻 Technical Stack

### Languages & Technologies
- **HTML5**: Semantic markup, form elements, media elements
- **CSS3**: Flexbox layout, gradients, animations, responsive design
- **JavaScript**: Form handling, validation, DOM manipulation, localStorage

### Specifications
- **HTML5 Features**:
  - Semantic elements (header, section, footer)
  - Media elements (img, video, audio)
  - Form input types (text, email, date, radio, checkbox, file)
  - Form controls (select, textarea)

- **CSS Features**:
  - Linear gradients
  - Flexbox layout
  - Media queries (responsive breakpoints)
  - Transitions and animations
  - Box shadows and border radius

- **JavaScript Features**:
  - Event handling
  - Form submission prevention
  - Email validation (regex)
  - FormData API
  - Console logging

---

## 📖 How to Customize

### Change Banner Image
Edit `event.html` line ~263:
```html
<img src="your-image.png" alt="Event Banner" class="banner-img">
```

### Change Video
Edit `event.html` line ~270:
```html
<source src="your-video.mp4" type="video/mp4">
```

### Change Audio
Edit `event.html` line ~282:
```html
<source src="your-audio.mp3" type="audio/mpeg">
```

### Change Color Scheme
Find and replace gradient colors in CSS:
```css
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
```

### Add More Form Fields
Copy any form group and modify:
```html
<div class="form-group">
    <label for="fieldname">Field Label</label>
    <input type="type" id="fieldname" name="fieldname">
</div>
```

---

## 🖥️ Browser Compatibility

| Browser | Version | Status |
|---------|---------|--------|
| Google Chrome | 90+ | ✅ Fully Supported |
| Mozilla Firefox | 88+ | ✅ Fully Supported |
| Apple Safari | 14+ | ✅ Fully Supported |
| Microsoft Edge | 90+ | ✅ Fully Supported |
| Mobile Browsers | Latest | ✅ Responsive |

---

## 📱 Responsive Design

The portal is fully responsive with breakpoints for:
- **Desktop**: 1024px and above (full layout)
- **Tablet**: 768px - 1023px (adjusted spacing)
- **Mobile**: Below 600px (stacked layout, full-width buttons)

Test by resizing your browser window or using mobile device emulator (F12 → Toggle Device Toolbar).

---

## 🔍 Form Validation

### Validation Rules
- **Full Name**: Required (must not be empty)
- **Email**: Required + valid format (regex pattern)
- **Event Date**: Required (must select date)
- **Terms**: Required (must check checkbox)
- **Other Fields**: Optional (can be left blank)

### Error Handling
```javascript
// Email validation regex
const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;

// Required field check
if (!email || !fullname || !eventdate) {
    alert('Please fill in all required fields.');
    return;
}

// Email format check
if (!emailRegex.test(email)) {
    alert('Please enter a valid email address.');
    return;
}
```

---

## 📊 Testing Results

### Media Element Testing
| Element | Status | Notes |
|---------|--------|-------|
| Event Banner | ✅ PASS | Displays correctly with dimensions |
| Video Player | ✅ PASS | Controls working (play, pause, timeline) |
| Audio Player | ✅ PASS | Controls working (volume, timeline) |

### Form Testing
| Test Case | Status | Result |
|-----------|--------|--------|
| Text Input | ✅ PASS | Accepts text input |
| Email Validation | ✅ PASS | Validates email format |
| Date Picker | ✅ PASS | Date selection works |
| Radio Buttons | ✅ PASS | Single selection enforced |
| Checkboxes | ✅ PASS | Multiple selection allowed |
| File Upload | ✅ PASS | File selection works |
| Form Submission | ✅ PASS | Data collected correctly |
| Form Reset | ✅ PASS | All fields cleared |

### Responsiveness Testing
| Device Type | Status | Notes |
|-------------|--------|-------|
| Desktop | ✅ PASS | Full layout displays correctly |
| Tablet | ✅ PASS | Properly adjusted for smaller screens |
| Mobile | ✅ PASS | Touch-friendly, stacked layout |

---

## 🎓 Learning Outcomes

This project demonstrates:
1. ✅ HTML5 semantic markup and structure
2. ✅ HTML5 media element integration
3. ✅ HTML5 form design and user input handling
4. ✅ CSS3 responsive design techniques
5. ✅ Modern web design principles
6. ✅ Client-side form validation
7. ✅ JavaScript DOM manipulation
8. ✅ User experience best practices
9. ✅ Cross-browser compatibility
10. ✅ Accessibility considerations

---

## 📖 Documentation Files

### EXPERIMENT_DOCUMENTATION.md
Comprehensive report including:
- Detailed implementation breakdown
- Complete testing checklist
- Validation summary
- Browser compatibility matrix
- Technical specifications

### QUICK_START.md
Quick reference guide with:
- Getting started instructions
- Feature overview
- Testing procedures
- Troubleshooting tips
- Customization hints

### BANNER_IMAGE_INSTRUCTIONS.md
Detailed guide for:
- Adding custom banner images
- Image specifications
- Supported formats
- Design recommendations
- Troubleshooting

---

## 🔒 Security Notes

This is a **front-end only demonstration**. For production use, implement:
- Server-side form validation
- HTTPS/SSL encryption
- CAPTCHA for spam prevention
- Input sanitization
- Secure database storage
- GDPR compliance
- Rate limiting
- CSRF protection

---

## 💡 Future Enhancements

Potential improvements:
- Backend database integration
- Email confirmation system
- Payment gateway integration
- User authentication
- Advanced event analytics
- Email notifications
- QR code generation
- Ticket management system
- Event schedule/agenda
- Speaker profiles

---

## 📞 Support & Contact

For questions or support, please refer to:
- **MDN Web Docs**: https://developer.mozilla.org/
- **W3C HTML5 Spec**: https://www.w3.org/TR/html/
- **Can I Use**: https://caniuse.com/ (browser compatibility)

---

## 📄 License

This project is created for educational purposes as part of an HTML5 experiment.

---

## 👨‍💻 Author

Created as **Experiment 1: Online Event Registration & Promotional Portal** using HTML5, CSS3, and JavaScript.

**Experiment Status**: ✅ **COMPLETE AND VALIDATED**  
**Date**: February 17, 2026  
**Version**: 1.0

---

## 🎯 Project Objectives - All Completed ✅

- [x] Design online event registration portal
- [x] Implement HTML5 media elements (image, video, audio)
- [x] Create comprehensive registration form
- [x] Add form validation and error handling
- [x] Design responsive user interface
- [x] Test across browsers and devices
- [x] Document implementation and testing
- [x] Prepare for deployment

---

## 📝 Notes

- All media files must be in the same directory as `event.html`
- Supported video formats: MP4, WebM, Ogg
- Supported audio formats: MP3, WAV, OGG
- Supported image formats: JPG, PNG, WebP, GIF
- Recommended banner size: 800 x 300 pixels
- Form data is logged to browser console for debugging

---

**Happy Event Registration! 🎉**

For more details, see the comprehensive documentation files included in this repository.
