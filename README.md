# Ram Arora Portfolio

A responsive static portfolio focused on finance, marketing and operations, prepared for ramarora09.com.

Includes a professional portrait, biography, education, finance research and marketing and operations projects, 21 filterable certificate previews (finance and markets, marketing and sales, operations and strategy, Excel and Power BI, AI and digital skills), with the first nine shown until "Show all" is pressed, contact links and an updated one-page resume. Projects include the Exide and Bharat Electronics finance studies, the S.S. Metal Industries industrial visit, Rooh-e-Attar, GymPulse (HR app design), a comparative health study and Project CONNECT. Report PDFs published here omit cover and peer-rating pages and any third-party contact details.

## Run or deploy

Serve this folder with any static web server. No site build or dependencies are required.

For GitHub Pages, select the main branch and repository root in the Pages settings. The CNAME file contains ramarora09.com; configure your domain DNS for your chosen hosting provider.

## Edit

- index.html: content and links
- styles.css: template styles
- ram.css: portfolio-specific responsive styles
- script.js: navigation and animated background
- certificates.js: certificate filters and viewer
- assets/: images and previews
- documents/: resume, reports, presentation and certificates
- scripts/build_resume.py: editable resume content and PDF generator

## Update the resume

The resume follows the LPU MBA CV format. Edit documents/Ram_Arora_Resume.docx in Word, export it to documents/Ram_Arora_Resume.pdf, then refresh the preview with Poppler: `pdftoppm -png -singlefile -scale-to-x 775 -scale-to-y -1 documents/Ram_Arora_Resume.pdf assets/resume-preview`, and bump the `?v=` query on the resume links in index.html.

scripts/build_resume.py generates the earlier one-page layout and is kept for reference only.
