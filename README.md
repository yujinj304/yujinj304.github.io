# Yujin Jeong's Personal Website

Welcome to the repository for my personal homepage, hosted on GitHub Pages.

- **Live Website**: [https://yujinj304.github.io](https://yujinj304.github.io)
- **Author**: Yujin Jeong (B.B.A. in Business Administration, Sungkyunkwan University)

## Overview

This website presents my background, projects, activities, technical skills, and contact details:

- **About**: Brief introduction and academic interests
- **Education**: Degree program, GPA, and relevant coursework at SKKU
- **Projects**: Campus AI Agent Web Service and Subway Safety Personnel Optimization Analysis
- **Experience & Skills**: Volunteering, programming languages, tools, and honors
- **Contact**: Email and GitHub links

## Credits & Acknowledgments

This website is built based on the **[al-folio](https://github.com/alshedivat/al-folio)** Jekyll theme created by Maruan Al-Shedivat and contributors. Powered by [Jekyll](https://jekyllrb.com/) and hosted on [GitHub Pages](https://pages.github.com/).

## Local Development

### Prerequisites

- Git
- Docker Desktop with Docker Compose
- A text editor such as Visual Studio Code

### Running the Website Locally

1. Clone the repository:

   ```bash
   git clone https://github.com/yujinj304/yujinj304.github.io.git
   cd yujinj304.github.io
   ```

2. Start Docker Desktop and run:

   ```bash
   docker compose up
   ```

3. Open http://localhost:8080 in your browser once Jekyll has started.

### Editing the Website

| File or Directory | Purpose                           |
| ----------------- | --------------------------------- |
| `_config.yml`     | Website configuration             |
| `_pages/`         | Website pages                     |
| `_data/`          | Structured website data           |
| `assets/`         | Images and other static resources |
| `README.md`       | Project documentation             |

### Previewing Changes

Create a separate branch before making changes. Edit the relevant files and check the local website to ensure everything works correctly before submitting a pull request.

To stop the local development server, press Ctrl+C and run:

```bash
docker compose down
```

For more information, refer to the [al-folio documentation](https://github.com/alshedivat/al-folio).
