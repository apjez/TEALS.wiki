# Web Development

In this exercise, we will explore the basics of web development as we create a personal Github pages website as an educational or learning artifact. By definition, such an artifact:
- Is lasting, durable, public, and materially present. By creating a public website using a publicly hosted service, we meet these requirements.
- Demonstrates an understanding of the concepts taught throughout the course. Beyond the content authored on the website, the underlying HTML, CSS, and javascript shows that the taught material can be applied in practice.

Our goal is to create a personal website that includes at least:
1. Three (3) unique pages with navigation between pages
2. One (1) image
3. One (1) hyperlink to an external page
4. Some degree of text formatting (e.g., headings, centered, etc.)

Additionally, we want to use our page to explore [accessibility standards](https://www.ada.gov/resources/web-guidance/) and [website portability](https://digital.gov/2013/06/11/responsive-design/), including elements like:
1. Color combinations that provide high-contrast between text and background.
2. Alternative text on images for individuals using screen readers.
3. Content that is able to respond to different browsers (desktop, mobile, etc.) and still be legible.

### Github Pages
The website we will create will be hosted on Github pages, a free platform used by many researchers and developers to publicize their work. There are many advantages of using pages to host your website as a developer including, but not limited to:
- Domain name services: rather than having to procure and maintain your own domain name, your website by default can be accessed at &lt;your_username&gt;.github.io.
    - _BUT_ if you have your own domain name, you can configure DNS to point to your pages site!
- Version control: because your website content is hosted in a git repository, you get the same benefits of incremental change tracking and versioning to review historical development and recovery based on previous snapshots.
- Automatic updates: any time you commit changes to your repo, Github actions will rebuild and deploy the new version of your website. This allows you to stage updates and commit when ready, controlling the timeline for content release.
- Jekyll themes: beyond explicitly crafting your own website theme and styles, you can apply templates using Jekyll, and reduce content to simpler markdown files.
    - A really powerful approach is to maintain your markdown development in a separate branch from the production website, and have Jekyll build files into the appropriate branch. This way, you can decouple changes to the underlying source files from the published content, for a better managed setup.

### HTML
HTML, or HyperText Markup Language, is the standard markup language for content meant to be displayed in a web browser. Browsers like Chrome, Firefox, and Safari receive HTML documents, either from a web server or local filesystem, and render the content to produce 

### CSS
Cascading Style Sheets, abbreviated as CSS, describes how to present a document written in a markup language such as HTML. The reason we use CSS is to separate the content and presentation, allowing for a setup that is more:
- accessible (correct semantics and user expectations),
- flexible (easier to stylize),
- responsive (faster to load), and
- cohesive (uniform page layout).

### Javascript
Javascript (not to be confused with Java) is a language used to create dynamic content in websites.