# 🛋️ Furnistore - Email Template

A professional, responsive email template designed for furniture and home decor e-commerce businesses. Compatible with **Modules Composer - Online Email Builder** and major Email Service Providers (ESP).

![Version](https://img.shields.io/badge/version-2.0-blue.svg)
![Compatibility](https://img.shields.io/badge/Modules%20Composer-Compatible-green.svg)
![License](https://img.shields.io/badge/license-Commercial-orange.svg)

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [File Structure](#file-structure)
- [Installation](#installation)
- [Usage](#usage)
- [Template Variants](#template-variants)
- [Customization](#customization)
- [ESP Compatibility](#esp-compatibility)
- [Documentation](#documentation)
- [Browser Support](#browser-support)
- [Support](#support)
- [Credits](#credits)

## 🎯 Overview

Furnistore is a beautifully designed email template specifically crafted for furniture stores, home decor businesses, and interior design companies. Built with responsive design principles and tested across 90+ email clients, this template ensures your marketing campaigns look perfect on any device.

### Key Highlights

- **📱 Fully Responsive**: Optimized for desktop, tablet, and mobile devices
- **🎨 Modern Design**: Clean, professional layout with stunning visuals
- **⚡ Easy to Customize**: No coding required with Modules Composer
- **📧 ESP Ready**: Compatible with Mailchimp, Campaign Monitor, and 28+ platforms
- **🔧 Modular Structure**: Mix and match pre-built modules
- **✅ Tested**: Verified across 90+ email clients and devices

## ✨ Features

### Template Components

- **Navigation Menu**: Easy-to-use top navigation with multiple links
- **Hero Section**: Eye-catching header with promotional content
- **Product Showcase**: Multiple product display layouts
  - 4-column product grid
  - 2-column featured products
  - Single product highlights
- **Category Tiles**: Visual category navigation grid
- **Feature Icons**: Service highlights (Free Shipping, 30-Day Return, etc.)
- **Promotional Sections**: Flexible content areas with CTAs
- **Social Media Links**: Footer social integration
- **Footer**: Complete contact information and links

### Design Features

- **Custom Fonts**: Poppins and Roboto (900+ Google Fonts available)
- **Color Customization**: Easy color scheme modifications
- **Background Images**: Full support with fallback colors
- **Border Radius Control**: Customizable button and image corners
- **Typography Control**: Full control over text styling
- **Show/Hide Elements**: Toggle visibility of any component
- **Spacing Control**: Adjust padding and margins

### Technical Features

- **HTML 4.01 Transitional**: Maximum email client compatibility
- **Outlook Support**: Special VML code for Outlook
- **Retina Ready**: High-DPI display optimized
- **Dark Mode Support**: Color scheme detection
- **Link Protection**: iOS/Gmail blue link prevention
- **MSO Conditionals**: Outlook-specific fixes

## 📁 File Structure

```
Furnistore-MP-new/
│
├── Documentation/                    # Complete documentation site
│   ├── index.html                   # Documentation homepage
│   ├── css/                         # Documentation styles
│   │   ├── style.css               # Main documentation styles
│   │   ├── bootstrap.min.css       # Bootstrap framework
│   │   ├── custom.css              # Custom documentation styles
│   │   └── ...
│   ├── fonts/                       # Icon fonts
│   │   └── font-awesome-4.3.0/
│   ├── images/                      # Documentation images
│   └── js/                          # Documentation scripts
│       ├── jquery.min.js
│       ├── bootstrap.min.js
│       └── syntax-highlighter/      # Code highlighting
│
├── HTML/                            # Email template files
│   ├── Furnistore-HTML.html        # Standard HTML version
│   ├── Furnistore-Mailchimp.html   # Mailchimp-ready version
│   ├── Furnistore-CampaignMonitor.html  # Campaign Monitor version
│   └── images/                      # Template images
│       ├── logo.jpg
│       ├── header.jpg
│       ├── product-*.jpg            # Product images
│       ├── fp-*.jpg                 # Featured product images
│       └── ...                      # Icons and assets
│
└── README.md                        # This file
```

## 🚀 Installation

### Option 1: Use with Modules Composer (Recommended)

1. **Sign up** for [Modules Composer](https://modulescomposer.com)
2. **Import** the Furnistore template
3. **Customize** using the visual builder
4. **Export** to your preferred ESP

### Option 2: Direct HTML Usage

1. **Clone or download** this repository
2. **Open** the HTML file in your preferred code editor
3. **Upload images** to your hosting service (Mailchimp, Dropbox, Imgur, etc.)
4. **Update** image URLs in the HTML
5. **Test** using a service like Litmus or Email on Acid
6. **Import** to your ESP

### Option 3: ESP-Specific Templates

Use the pre-configured versions:
- `Furnistore-Mailchimp.html` → Import directly to Mailchimp
- `Furnistore-CampaignMonitor.html` → Import to Campaign Monitor

## 💡 Usage

### Getting Started

1. **Choose your template version** based on your ESP
2. **Open the HTML file** in a text editor
3. **Customize the content**:
   - Replace placeholder text
   - Update product names and prices
   - Modify call-to-action buttons
   - Change navigation links

### Image Hosting

For best results, host your images on a reliable CDN:

**Recommended Services:**
- Mailchimp Media Library (if using Mailchimp)
- Dropbox Public Links
- Imgur
- AWS S3
- Cloudinary

**Important:** Always use absolute URLs (starting with `http://` or `https://`)

### Testing Your Email

Before sending, test your email using:
- [Litmus](https://litmus.com)
- [Email on Acid](https://www.emailonacid.com)
- [Mail Tester](https://www.mail-tester.com)

## 📝 Template Variants

### 1. Standard HTML Version
**File:** `Furnistore-HTML.html`
- Clean HTML structure
- Use with any ESP
- Maximum flexibility

### 2. Mailchimp Version
**File:** `Furnistore-Mailchimp.html`
- Mailchimp merge tags ready
- `*|MCPREVIEW|*` preheader text
- `*|ARCHIVE|*` web version link
- Unsubscribe footer included

### 3. Campaign Monitor Version
**File:** `Furnistore-CampaignMonitor.html`
- Campaign Monitor syntax
- `<webversion>` tags
- `<unsubscribe>` links
- Optimized for CM editor

## 🎨 Customization

### Using Modules Composer

1. **Select Modules**: Choose from pre-built sections
2. **Style Template**: 
   - General Settings (body, fonts, title)
   - Module Settings (backgrounds, colors, typography)
   - Show/Hide Elements
3. **Customize Content**:
   - Update text using the text editor
   - Replace images with your own
   - Modify button text and links
4. **Export**: Download your customized template

### Manual Customization

#### Changing Colors

Find and replace hex color codes:
```css
/* Primary Background */
#e4eef0 → Your color

/* Button Background */
#000000 → Your color

/* Text Color */
#333333 → Your color
```

#### Updating Typography

Find the `<style>` section and modify:
```css
font-family:'Poppins',Arial,Helvetica,sans-serif;
font-size:16px;
font-weight:700;
color:#333333;
```

#### Replacing Images

1. Host your image
2. Find the `<img>` tag
3. Replace the `src` URL:
```html
<img src="YOUR_IMAGE_URL_HERE" alt="description">
```

#### Modifying Buttons

Update button text and links:
```html
<a href="YOUR_LINK_HERE" style="...">
  <span>YOUR BUTTON TEXT</span>
</a>
```

### Responsive Settings

All responsive styles are defined in the `<style>` section:
```css
@media only screen and (max-width: 600px) and (min-width: 320px) {
  /* Mobile styles */
}
```

## 📮 ESP Compatibility

Tested and compatible with:

### Major Email Service Providers
- ✅ Mailchimp
- ✅ Campaign Monitor
- ✅ Constant Contact
- ✅ AWeber
- ✅ GetResponse
- ✅ ActiveCampaign
- ✅ SendGrid
- ✅ MailerLite
- ✅ ConvertKit
- ✅ Klaviyo
- ✅ Sendinblue (Brevo)
- ✅ HubSpot
- ✅ Drip
- ✅ Moosend
- ✅ Omnisend

### Email Clients
- ✅ Gmail (Desktop & Mobile)
- ✅ Outlook 2007-2021
- ✅ Outlook.com
- ✅ Apple Mail (iOS & macOS)
- ✅ Yahoo Mail
- ✅ AOL Mail
- ✅ Thunderbird
- ✅ Samsung Mail
- ✅ Gmail App (iOS & Android)

## 📖 Documentation

### Accessing Documentation

1. **Local**: Open `Documentation/index.html` in your browser
2. **Features**:
   - Interactive navigation
   - Code examples
   - Visual guides
   - Dark mode support

### Documentation Sections

- **Select Modules**: How to choose components
- **Style Template**: General and module settings
- **Background Images**: Adding and customizing backgrounds
- **Color Picker**: Changing colors
- **Typography**: Font customization
- **Text Editor**: Content updates
- **Images**: Replacing graphics
- **Buttons**: CTA customization
- **Border Radius**: Styling corners
- **Show/Hide**: Toggling elements

## 🌐 Browser Support

### Desktop Browsers
- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Internet Explorer 9+

### Mobile Browsers
- iOS Safari (iOS 10+)
- Chrome Mobile
- Samsung Internet
- UC Browser

## 🔧 Technical Specifications

### Email Width
- **Desktop**: 800px (outer table)
- **Content**: 600px (inner table)
- **Mobile**: 100% fluid width

### Font Stack
```
Primary: 'Poppins', Arial, Helvetica, sans-serif
Secondary: 'Roboto', Arial, Helvetica, sans-serif
```

### Color Scheme (Default)
- Background 1: `#e4eef0` (Light Blue)
- Background 2: `#eff0e4` (Light Green)
- Button: `#000000` (Black)
- Accent: `#efdaab` (Light Gold)
- Text: `#000000` / `#333333`

### Image Formats
- **Recommended**: JPG for photos, PNG for logos/icons
- **Max Width**: 800px for best results
- **Optimization**: Compress images to reduce file size

## 🤝 Support

### Getting Help

1. **Documentation**: Check the included documentation first
2. **Email Support**: Contact the author at [Psd2Newsletters](https://psd2newsletters.com)
3. **Modules Composer**: Visit [ModulesComposer.com](https://modulescomposer.com) for builder support

### Common Issues

#### Images Not Displaying
- Ensure images are hosted on a public URL
- Check that URLs start with `http://` or `https://`
- Verify image URLs are not blocked by firewalls

#### Outlook Rendering Issues
- VML code is included for Outlook
- Some CSS properties may not work in Outlook 2007-2019
- Use background colors as fallbacks

#### Mobile Responsiveness
- Test on actual devices, not just browser resize
- Some email clients strip responsive code
- Fallback styles ensure basic functionality

## 👨‍💻 Credits

### Created By
**Yannis Antonopoulos | Psd2Newsletters**
- Website: [Psd2Newsletters.com](https://psd2newsletters.com)
- Email Builder: [ModulesComposer.com](https://modulescomposer.com)

### Resources Used
- **Bootstrap**: Front-end framework
- **Font Awesome**: Icon font library
- **Google Fonts**: Poppins and Roboto fonts
- **jQuery**: JavaScript library
- **PrettyPhoto**: Lightbox plugin
- **Syntax Highlighter**: Code highlighting

### Version Information
- **Template Name**: Furnistore
- **Version**: 2.0
- **Release Date**: 2021
- **Last Updated**: October 2025

## 📄 License

This is a commercial email template. Usage rights depend on your purchase license.

**Typical License Includes:**
- ✅ Use for yourself or one client
- ✅ Modify and customize as needed
- ✅ Create end products for clients
- ❌ Resell or redistribute the template
- ❌ Share with others who haven't purchased

Please check your purchase agreement for specific terms.

## 🔄 Changelog

### Version 2.0 (Current)
- Updated compatibility with Modules Composer
- Enhanced mobile responsiveness
- Improved Outlook support
- Added dark mode detection
- Updated documentation
- Performance optimizations

### Version 1.0
- Initial release
- Basic email template structure
- Core modules included

---

## 🚦 Quick Start Checklist

- [ ] Choose your template variant (HTML/Mailchimp/Campaign Monitor)
- [ ] Upload your logo and product images
- [ ] Update all image URLs in the HTML
- [ ] Customize colors to match your brand
- [ ] Update all text content and links
- [ ] Replace social media links
- [ ] Test in multiple email clients
- [ ] Send test emails to yourself
- [ ] Import to your ESP
- [ ] Send to your mailing list

---

## 📞 Need Help?

If you have questions or need assistance:

1. 📖 Check the **Documentation** folder
2. 🌐 Visit [ModulesComposer.com](https://modulescomposer.com)
3. 📧 Contact **Psd2Newsletters** support
4. 💬 Check your purchase platform for support options

---

**Happy Email Marketing! 📧✨**

Built with ❤️ by Psd2Newsletters
