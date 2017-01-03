## USU Employed

### Jan
* Expand site documentation 
   * The documentation for the course was previously located on the [`About` page](http://www.datacarpentry.org/semester-biology/nav/about/). This documentation was reorganized and expanded in [`docs/`](http://www.datacarpentry.org/semester-biology/docs/) to include `course/`, `site/`, and `template/` materials. The goal was to provide ample resources for the navigation and customization of the course by collaborating instructors.
* Revise home page
   * The home page and sidebar were reorganized for clarity to distinguish important links for students and instructors.
* Restructure lecture materials
   * Lecture materials for the course were decentralized and stored in many places. This project moved all of the materials into [`materials/`](http://www.datacarpentry.org/semester-biology/materials/) and organized the course relevant materials into [`lectures/`](http://www.datacarpentry.org/semester-biology/lectures/). The `lectures/` pages are integrated into the automated `schedule` using the `yaml` tag `title:`.
* Add Good Style problem
   * [Link to exercise](http://www.datacarpentry.org/semester-biology/exercises/Good-style-format-the-code-R/)
* Revise NEON Database problem
   * [The exercise](http://www.datacarpentry.org/semester-biology/exercises/Neon-neon-database-R/) was revised to include import of the data and a `JOIN` problem.

### Feb
* Update site configuration
   * Jekyll and GitHub pages required an update to `_config.yml`. `markdown:` was updated from `rdiscount` to `kramdown`. `highlighter:` was updated from `pigments` to `rouge`.
* Customize 'Page not found' response
   * [The 404 page](http://www.datacarpentry.org/semester-biology/404) opens when a url entered within the site is not valid. This page was customized to include useful information to troubleshoot the invalid link/url, to try and navigate to the desired page, or to seek help.
* Combine Intro to R weeks
   * The first three weeks of introductory R material were combined into two weeks. The first week covers expressions, variables, and data structures. The second week focuses on data frame manipulation with `dplyr`.


## UF Employed

### Mar
* Restructure schedule page build and organization
    * The schedule page build organizes `assignments/`, `readings/`, and `lecture/` by `title:`. The restructure replaced a clunky `subtitle:` tag with `element` that refined automation. This move coincided with a reorganization of `title:` to replace a numbering scheme with descriptive names. 
* Add missing links to home page 
* Update Figshare and Data Carpentry links

### Apr
* Update file names
    * The `element` pages retained file names with numbering that was updated to match the descriptive `title:`.
* Update site index pages
    * The index page for `materials/`, `lectures/` and `exercises/` needed to be updated to match the new site structure.
* Update site formatting for `kramdown`
    * Headings, code blocks, and table sections needed to be revised to match the `kramdown` site rendering.
* Update README to match new site structure and documentation

### May
* Revise site navigation
   * Site navigation was revised to a hierarchical set of navigation pages to limit the number of top-level navigation links on the sidebar. The second level of link pages are organized in [`nav/`](http://www.datacarpentry.org/semester-biology/nav/). The links are complemented by icons.
* Revise exercise file structure
   * The file names and yaml were updated for all of the files in `exercises/`. File names were revised to the form: `Topic-title-language.md`. Numbered titles were replaced with descriptive names. Solutions and follow-up links were also revised to maintain parallel structure.
 
## Memorable Comments

* "This looks awesome! Great work."
* "May I just say that nicely delineated PRs and clear commit/PR messages make it really easy to move through reviews quickly. It's really nice tradecraft."
* "I really like the shift to `element` to generalize the structure."
* "I don't like the use of bolding inside of sentences. I tend to think that if one needs that sort of thing it's a sign that the text should be more concise instead."