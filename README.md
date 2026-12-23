# Aadil Suleman’s engineering portfolio

Open `index.html` in a browser. The portfolio is a static site and needs no build step or dependencies.

- Edit the homepage introduction, education, experience, project cards, and skills in `index.html`.
- Edit featured project write-ups in the three HTML files in `projects/`. Each has its own permanent URL and a link back to the homepage.
- Create an `assets/` folder for approved photos, screenshots, drawings, and files. Use `assets/filename.webp` from the homepage and `../assets/filename.webp` from a project page.
- Add the résumé and verified profile or contact links in the header once they’re ready. Use a public-facing résumé and the contact method you want recruiters to use.

To add a figure, place markup like this after the project header. Use alternative text and captions that explain what the image shows.

```html
<figure class="project-figure">
  <img src="../assets/wing-revision.webp" alt="Description of the engineering detail shown" loading="lazy">
  <figcaption>What changed in this revision.</figcaption>
</figure>
```

To publish, upload the contents of this folder together, including `projects/` and any assets you add.
