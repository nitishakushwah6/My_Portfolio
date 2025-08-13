# Modern React Portfolio

A beautiful, responsive portfolio website built with React, Tailwind CSS, and Framer Motion. Features dark/light mode, smooth animations, and optimized performance.

## ✨ Features

- **🎨 Modern Design**: Clean, professional design with beautiful gradients and animations
- **📱 Responsive**: Fully responsive design that works on all devices
- **⚡ Performance Optimized**: Lazy loading, optimized images, and fast loading times
- **🎭 Smooth Animations**: Beautiful animations powered by Framer Motion
- **🔍 SEO Optimized**: Meta tags, Open Graph, and proper semantic HTML
- **📄 Multi-page Navigation**: React Router for seamless page transitions
- **📧 Contact Form**: Functional contact form with validation
- **🎯 Project Showcase**: Filterable project gallery with detailed information

## 🚀 Tech Stack

- **Frontend**: React 18, Tailwind CSS, Framer Motion
- **Routing**: React Router DOM
- **Icons**: Lucide React
- **Build Tool**: Create React App
- **Deployment**: Vercel/Netlify ready

## 📦 Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/nitishakushwah6/My_Portfolio.git
   cd My_Portfolio
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm start
   ```

4. **Open your browser**
   Navigate to `http://localhost:3000`

## 🛠️ Build for Production

```bash
npm run build
```

## 📁 Project Structure

```
src/
├── components/          # Reusable components
│   ├── Navbar.js       # Navigation component
│   ├── Hero.js         # Hero section
│   └── ThemeToggle.js  # Dark/light mode toggle
├── contexts/           # React contexts
│   └── ThemeContext.js # Theme management
├── pages/              # Page components
│   ├── Home.js         # Home page
│   ├── About.js        # About page
│   ├── Projects.js     # Projects page
│   ├── Skills.js       # Skills page
│   └── Contact.js      # Contact page
├── App.js              # Main app component
├── index.js            # App entry point
└── index.css           # Global styles
```

## 🎨 Customization

### Personal Information
Update the following files with your information:

- **Hero.js**: Update name, title, and social links
- **About.js**: Update personal information and skills
- **Projects.js**: Add your projects with images and links
- **Skills.js**: Customize your skills and experience levels
- **Contact.js**: Update contact information and social links

### Styling
- **Colors**: Modify the color scheme in `tailwind.config.js`
- **Fonts**: Update fonts in `tailwind.config.js` and `public/index.html`
- **Animations**: Customize animations in `src/index.css`

### SEO
Update the following in `public/index.html`:
- Title and meta description
- Open Graph tags
- Twitter Card tags
- Favicon


## 🔧 Available Scripts

- `npm start` - Start development server
- `npm run build` - Build for production
- `npm test` - Run tests
- `npm run eject` - Eject from Create React App

