Background: https://search.gov/manual/govbox-jobs.html

# Steps
1. Create a test affiliate.
1. In Super Admin, edit your affiliate (`/admin/affiliates`).
1. In the "Settings" section, select an Agency from the agency drop-down menu.
1. In the "Enable/disable Settings" section, check the box for "Jobs Enabled".
1. Click the Update button to save your changes.
1. If necessary, add the appropriate organization code(s) to your test agency (`/admin/agencies`). A list of organization codes can be found via the [USAJOBS API](https://data.usajobs.gov/api/codelist/agencysubelements).
1. Click the id of your affiliate to access the Admin pages.
1. In the "Modules" section of the "Display" admin page for your affiliate (`sites/{site id}/display/edit`), you should see "Job openings" set to ON. If not, set it to ON, and click "Save".
1. Visit the search page for your affiliate (`/search?affiliate={affiliate name}`).
1. Search for a term that might return jobs results, such as "employment"

You should see results in the Jobs module at the top of the search results:
![jobs module](https://d3qcdigd1fhos0.cloudfront.net/blog/img/govbox-jobs.png)

