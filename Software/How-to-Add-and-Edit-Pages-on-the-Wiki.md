
The wiki is actually a completely separate `git` repository of markdown files and images that you can clone by running:

```
git clone https://github.com/Hyp-ed/hyped-2027.wiki.git
```

**All text wiki files must be in markdown!** 

## Wiki Repository Structure

Store pages in the directory for the team that maintains them. Shared welcome and onboarding pages live in the root-level `index/` directory, which the HYPED website displays separately above the team documentation.

```text
hyped-2027.wiki/
  index/
    Home.md
    Onboarding.md
  Dynamics/
  Statics/
  Electromagnetics/
  Power/
  Electronics/
  Software/
    HomeSoftware.md
    How-to-Add-and-Edit-Pages-on-the-Wiki.md
    PR&CR.md
    Technical-Guides/
    boards/
    general/
    sensors/
    telemetry/
  Research/
  Marketing/
  Sponsorship/
  Outreach/
  _Sidebar.md
```

The existing technical documentation belongs to Software, including its board and sensor documentation. Add other teams' documentation to their own directories rather than moving Software's pages based only on their subject.

GitHub Wiki page URLs are flat: the filename, not the directory, identifies the page. Moving `HomeSoftware.md` into `Software/` therefore preserves its URL. **Filenames must be unique across the entire Wiki, ignoring case.** For new pages, use descriptive, team-prefixed filenames such as `Dynamics-Overview.md` rather than creating another `Home.md`, `Overview.md` or `README.md` in each directory.

The website's team tree follows `_Sidebar.md`, not the folder structure automatically. Add each new page beneath its team there. Empty team directories contain `.gitkeep` so Git retains them; these are not Wiki pages. Empty team sections stay hidden on the website until a page is linked beneath them. You can remove a team's `.gitkeep` when it contains real files.

**Important directories/files:**

* Create a root-level `images/` directory when adding local images, with team subdirectories such as `images/Dynamics/`. Do not move or remove images referenced by existing pages.
* `_Sidebar.md` is another markdown file which contains an indented list of text or links to other wiki pages and is displayed on the right-hand side of the wiki on GitHub. (See the section on the sidebar below.)

## Adding pages

Prefer creating Markdown files in the appropriate team directory in your local clone, updating `_Sidebar.md`, and committing and pushing both together. If you create a page through GitHub's web interface, move the file into its team directory in the local clone afterwards, keeping its filename unchanged.

**Note: You must manually add a link to your new page to the sidebar, explained below.**

## Removing pages

When on the web interface, navigate to the wiki page you want to delete. Click on the `Edit` button next to the `New Page` button in the top right. Now simply click the `Delete` button, again in the top right. Alternatively, just remove the file in your local repo, commit the change, and then push that. Obviously please do not delete other people's wiki pages. 

**Note: You must manually remove the link to the deleted page in the sidebar, explained below.**

## Editing pages

When on the web interface, navigate to the wiki page you want to edit. Click on the `Edit` button next to the `New Page` button in the top right. You can also just edit the markdown file in your local repo, commit the changes, and then push that. The sidebar does not need to be updated, unless you want to change the location of the page within the sidebar (see the sidebar section below).

## Updating the sidebar

**This is important.** The sidebar is simply a markdown file named `_Sidebar.md` which contains an indented list of links. These links are primarily links to our own wiki pages, but can be to other webpages as well. Whenever you add/delete or change the location of a page *within* the sidebar, **you must manually** update `_Sidebar.md`. This can be done either in your cloned repo of the wiki, or by clicking the little edit button when you hover over the sidebar in the web interface. It is a simple indented list (indents are two spaces), structured like so:

```
* [Name of link](url goes here)
* [Root level of sidebar](url goes here)
  * [An indented link](url goes here)
  * [Use two spaces for indents](url goes here)
* Can also just be text, doesn't have to be a link!
```

Link to the page's filename without `.md` or its directory. For example, a file named `Dynamics/Dynamics-Overview.md` is linked as `[Overview](Dynamics-Overview)` beneath `* Dynamics`. You can add the file and sidebar entry in the same commit. Use URL encoding for special characters, for example `PR%26CR` for `PR&CR.md`.

Keep the shared Home and Onboarding entries at the top. They are rendered separately on the website because their files are under `index/`. Use two-space indentation for each level beneath a team. Every published page should have one sidebar entry; do not list the same page under multiple teams.

## Publishing changes

This Wiki has its own Git repository, separate from the website. Run these commands from inside `hyped-2027.wiki`, review the changes, then commit and push to the Wiki remote:

```bash
git status
git diff
git add -A
git commit -m "Update team documentation"
git push
```

Local, unpushed changes are not served by the website. No website deployment is needed for content-only Wiki changes. After pushing, allow the website's background refresh to pick them up; under regular traffic this normally takes around six minutes plus fetch time.

## Adding images

Since the wiki is just a git repo, we keep all of our images that our wiki markdown pages use inside of the `images` directory. Within this directory, feel free to create further directories to keep stuff organized, but note this does not have any effect on presentation; it is purely for organization. Note that all of this must be done in a local clone of the repo, since there is no web interface equivalent.

To use an image in a wiki page, simply move your image file somewhere in the `images` directory, and use the following markdown to display it:

```
[[/images/path/to/image.jpg | height = 200px]]
```

You can specify the height of the image, and the width will also be automatically adjusted to scale.

Please do not go crazy on the amount of images you use, since they are quite large files and slow down cloning and pulling of the wiki repo. If you no longer display your image in a wiki page or simply removed the entire wiki page, **remember to remove the respective image file!** This is done by simply removing the image file, committing the change, and pushing as usual.
