# Heijo Studio Landing Page

## Add a project to the website

Have your project name, write-up, cover photo, and gallery photos ready. You can do the whole submission in your browser. For an example of a finished project, see [El Futuro](https://heijostudio.com/works/interior/el-futuro).

### 1. Open the editor and start a draft

1. Open the [Heijo Studio editor](https://heijostudio.com/keystatic) and sign in with GitHub. If you can sign in but can’t open the editor, ask the site maintainer to check your access.
2. On the editor’s **Dashboard**, find **Current branch** and click **New branch…**. A branch is a separate place to save your draft. Give it a name based on the project, such as `courtyard-house`. If the editor shows a **Based on** choice, select `main`. Click **Create**.
3. Under **Collections** on the left, choose **Architecture**, **Construction Engineering**, **Interior**, or **Products**. Click **Add** in the top right.

The screenshots show the local editor. The online dashboard also has the branch controls used in step 2.

![Architecture selected in the left sidebar, with the blue Add button in the top right](docs/images/keystatic-collection.png)

### 2. Add the project title, photos, and text

1. Type the project name in **Title**. The editor fills in **SEO-friendly slug**, the last part of the page address. For example, “Courtyard House” becomes `courtyard-house`. Leave the slug as it is once the page is live so existing links still work.
2. Under **Thumbnail**, click **Choose file** and upload your cover photo. This is the photo people see on the Works listing and at the top of the project page.

![New project form showing the example title, its generated slug, the Thumbnail file picker, and the Gallery Add button](docs/images/keystatic-project-form.png)

3. Under **Gallery**, click **Add** for each photo. In the box that opens, click **Choose file**, write a short description in **Alt text** (for example, “View from the living room into the courtyard”), and click **Add**. Add the photos in the order you want people to see them.

![Gallery dialog with a Choose file button, an Alt text box, and an Add button](docs/images/keystatic-gallery.png)

4. Scroll down to **Content** and write or paste the project story. In **SEO Description**, write a one-sentence summary for search results and shared links.
5. Add **Tags** such as `residential` if they fit. Fill in **Location**, **Size**, **Design**, and **Construction** where known. The **Construction** field asks for a full date, and the site shows the year.

### 3. Save and send it for review

1. Click **Create** in the top right to save your project. If the editor asks where to save it, choose **Create branch and save**. If you come back to edit the draft later, click **Save** after making changes.
2. Return to the editor’s **Dashboard** and click **Create pull request** under **Current branch**. A pull request asks the site maintainer to review and publish your draft. On GitHub, give it a clear title such as “Add Courtyard House project” and click **Create pull request**. Send the link to the site maintainer.
3. If a preview link appears on the pull request, open it and find your project under **Works**. Check the cover photo, gallery order, and text. If there’s no preview link, the maintainer can help you preview it.
4. The project goes live after the maintainer approves and merges the pull request and the website finishes deploying. You can then find it on the [Works page](https://heijostudio.com/works).

### Local editing for developers

Run `pnpm install` and `pnpm dev`, then use the [local editor](http://localhost:4321/keystatic). After saving, check `/works` and `/works/<category>/<slug>` (use `construction-engineering` for that category). Include the generated content and image files in your pull request. See the [El Futuro source entry](src/content/works/interior/el-futuro.md) for a working example.

## 🧞 Commands

All commands are run from the root of the project, from a terminal:

| Command                | Action                                           |
| :--------------------- | :----------------------------------------------- |
| `pnpm install`         | Installs dependencies                            |
| `pnpm dev`             | Starts local dev server at `localhost:4321`      |
| `pnpm build`           | Build your production site to `./dist/`          |
| `pnpm preview`         | Preview your build locally, before deploying     |
| `pnpm astro ...`       | Run CLI commands like `astro add`, `astro check` |
| `pnpm astro -- --help` | Get help using the Astro CLI                     |
