# React Blur Admin

A **React implementation** of the popular [Blur Admin theme](http://akveo.com/blur-admin/) by [akveo](http://akveo.com/blur-admin/).  
This project brings the Blur Admin design and UI components into the React ecosystem, making it easier to build modern admin dashboards.

⚠️ **Note:** This is a **partial implementation** of Blur Admin. It includes core styles and essential components required for pages and layouts to load correctly.

👉 For individual pages, demos, and layouts, check out the [React Webpack Skeleton repo](https://github.com/knledg/react-webpack-skeleton).

---

## 📊 Build Status

[![CircleCI](https://circleci.com/gh/knledg/react-blur-admin/tree/master.svg?style=svg)](https://circleci.com/gh/knledg/react-blur-admin/tree/master)

---

## 🚀 Installation & Quick Start

1. **Clone the repository**  
   ```bash
   git clone https://github.com/knledg/react-blur-admin.git
   cd react-blur-admin
   ```

2. **Install dependencies**  
   ```bash
   npm install
   ```

3. **Run the development server**  
   ```bash
   npm start
   ```

4. **Build for production**  
   ```bash
   npm run build
   ```

---

## ✅ Features Implemented

- Text Inputs  
- Buttons  
- Editable Fields  
- Loading Spinner  
- Tables (basic tables only, not smart tables)  
- Tabs  
- Switches  
- Select Dropdowns  
- Progress Bars  
- Panels  
- Pages  
- Textareas  
- Pagination (with additional flexibility compared to Blur Admin’s original implementation)  
- Notifications  
- Alerts  

---

## 🚧 Features Pending Implementation

- Accordions  
- Sliders  
- Searchable Table Columns  
- Tag Inputs  

---

## 📦 Dependencies

This project relies on:  

- **Bootstrap CSS**  
- **Bootstrap-Select CSS**  
- **Bootstrap-Switch CSS**  
- **Blur CSS**  
- **Flexbox** for layout (rows/columns)  
- **EventEmitter** (implemented in `lib/event-bus`) for global notifications without requiring a Flux implementation  

---

## 📖 Versioning (SemVer)

This project follows **Semantic Versioning (SemVer)**.  

- Before **v1.0.0**:  
  - **Minor updates** → may introduce breaking changes  
  - **Patch updates** → reserved for bug fixes or minor enhancements  

---

## 👨‍💻 Contributing

We welcome contributions! 🚀  

- Please keep pull requests **small and focused**.  
- Ensure linting and tests pass before committing:  

```bash
npm run lint && npm run test
```

- To automate this check before pushing, you can add a `pre-push` Git hook:  

```bash
#!/usr/bin/env bash
npm run lint && npm run test
```

Make it executable with:  

```bash
chmod ugo+x .git/hooks/pre-push
```

---

## 📘 Example Usage

A sample **React Webpack Skeleton** implementing React Blur Admin’s layout and components will be linked soon.  

Meanwhile, you can explore the source code of demo pages in this repository to see how each component is used.

---

## 🙌 Credits

- Theme design: [akveo](http://akveo.com/blur-admin/)  
- React implementation: [knledg](https://github.com/knledg)  
