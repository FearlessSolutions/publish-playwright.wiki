>[!important]
>All of the files in this section should be created in the `gh-pages` branch.

## Set Up the Directory Structure

Add the following file structure. The GitHub Actions assume this file structure, so they would need to be updated accordingly if the structure is changed.

```
|--  _data
	|--  coverage
|-- coverage
```

## Create the Threshold Data File

Create `_data/coverage/thresholds.yml` this will hold our pass and fail threshold for test coverage so that the percentages can be color coded to their coverage level. You can set whatever you want for your project, but you will want the pass values to match your threshold definition from your test configuration.

```yml
pass:
  lines: 90
  functions: 85
  statements: 90
  branches: 80

fail:
  lines: 70
  functions: 65
  statements: 70
  branches: 60
```

## Create Coverage Result Filter

Create `_plugins/coverage-result-filter.rb`. The helper method `coverage_status` takes in the percent coverage from the coverage report data and compares it to the values in `_data/coverage/thresholds.yml` to determine if the coverage passes, fails, or is between passing and failing

```rb
module Jekyll
  module CoverageResultFilter
    def coverage_status(input, name)
      if input >= @context.registers[:site].data["coverage"]["thresholds"]["pass"][name]
        "pass"
      elsif input >= @context.registers[:site].data["coverage"]["thresholds"]["fail"][name]
        "warn"
      else
        "fail"
      end
    end
  end
end

Liquid::Template.register_filter(Jekyll::CoverageResultFilter)

```

## Create Code Coverage Report Summary Snippet

> [!note] 
> The coverage data comes from the Istanbul json coverage summary in this format.
> 
>```json
>{
>  "total": {
>    "lines":{
>      "total":4754,
>      "covered":4405,
>      "skipped":0,
>      "pct":92.65
>    },
>    "statements":{
>      "total":5206,
>      "covered":4800,
>      "skipped":0,
>      "pct":92.2
>    },
>    "functions":{
>      "total":1556,
>      "covered":1362,
>      "skipped":0,
>      "pct":87.53
>    },
>    "branches":{
>      "total":2846,
>      "covered":2337,
>      "skipped":0,
>      "pct":82.11
>    },
>    …
>  },
 >  …
>}
>```

Create a file `_includes/coverage-summary.html` to display the data from the json summary report. This is an example of what we are using.

>[!tip]
>_includes/coverage-summary.html
>
>This snippet expects values to be passed in using parameters `total` (JSON code coverage report data) and `branch` (the branch the report ran on, for now this is always `main`).
>```html
>{% if include.total %}
>  <!-- if total was included, display the summary -->
>  <div class="test-coverage-report-container">
>    <!-- loop through the keys in total -->
>    {% for stat in include.total %}
>      <!-- assign the key to name -->
>      {% assign name = stat[0] %}
>      <!-- the coverage summary includes a field called "branchesTrue", but we want to skip it because it's a duplicate of "branches" -->
>      {% if name != "branchesTrue" %}
>        <!-- assign the value to values -->
>        {% assign values = stat[1] %}
>        <div class="stat-container">
>          <div class="stat-header">
>            <!-- Liquid provides a helper method to capitalize text -->
>            {{ name | capitalize }}
>          </div>
>          <!-- use the custom coverage_status filter with the stat name to get the correct styling for the percent -->
>          <div class="stat-percent coverage-{{ values.pct | coverage_status: name }}">
>            <!-- Liquid provides a helper method for rounding floats to a number -->
>            {{ values.pct | round: 1 }} %
>          </div>
>          <div class="stat-fraction">
>            {{ values.covered }} / {{ values.total }}
>          </div>
>        </div>
>      {% endif %}
>    {% endfor %}
>  </div>
>  <div class="coverage-link">
>    <!-- Liquid provides a helper method that will create the link relative to the baseurl set in _config.yml -->
>    <a href="{{ '/coverage' | relative_url }}" target="_blank">View Full Report</a>
>  </div>
>{% else %}
>  <!-- if the total was not included, display a message that there is nothing to display -->
>  <div>There is currently no coverage report for {{ include.branch }}.</div>
>{% endif %}
>```

## Add Styling for Code Coverage Summary

Create a custom CSS file for styling your reports. This may also be done as part of the site CSS file. This is an example of what we are using.

>[!tip]
>assets/css/coverage.css
>```css
>.test-coverage-report-container {
>  display: flex;
>  flex-direction: row;
>  gap: 1rem;
>}
>
>.stat-container {
>  border: 1px solid #d0d7de;
>  border-radius: 6px;
>  width: 100%;
>  padding: 1rem;
>  display: flex;
>  flex-direction: column;
>  align-items: center;
>  gap: 1.5rem;
>}
>
>.stat-header {
>  font-size: large;
>  font-weight: 500;
>}
>
>.stat-percent {
>  font-size: xx-large;
>  font-weight: bolder;
>  flex-grow: 1;
>}
>
>.stat-fraction {
>  font-size: smaller;
>  font-weight: normal;
>}
>
>.coverage-link {
>  margin-top: 1rem;
>  display: flex;
>  justify-content: end;
>  min-height: 1rem;
>}
>
>.coverage-pass {
>  color: rgb(2, 119, 2);
>}
>
>.coverage-fail {
>  color: rgb(155, 0, 0);
>}
>
>.coverage-warn {
>  color: rgb(243, 186, 17);
>}
>```

>[!tip]
>With our snippet and styling, our code coverage summary looks like this.
>
>![CleanShot 2025-02-26 at 11 13 57](https://github.com/user-attachments/assets/e1deb8a0-287e-442a-9153-7e88efd5debb)

## Create Coverage Index Page

Create the file `coverage.markdown` to display the coverage report summary for main. It will be accessible at `/coverage-report`. This is an example of what we are using.

>[!tip]
>coverage.markdown
>
>This example uses the coverage summary snippet to display the coverage report summary for main.
>```markdown
>---
># the header for the page
>title: "Code Coverage Report"
># the link to page https://jekyllrb.com/docs/permalinks/
>permalink: coverage-report/
>---
>
><div>
>  <!-- Get the data from the `total` field in `_data/coverage/coverage-summary.json` and assign it to a variable called `total`. -->
>  {% assign total = site.data.coverage.coverage-summary.total %}
>  <!-- Include the html snippet in `_includes/coverage-summary.html` with the parameters "main" as `branch` and the totals from the data as `total`. -->
>  {% include coverage-summary.html branch="main" total=total %}
></div>
>```

## Update the Index Page to Display Code Coverage Reports

Open `index.markdown` and add the code coverage reports. This is an example of what we are using.

>[!tip]
>index.markdown
>```markdown
>---
>---
>
><div class="reports">
>  <div class="main-reports">
>    <h2>Main</h2>
>
>    <h3>Code Coverage</h3>
>    <!--
>      Jekyll provides access to YAML, JSON, CSV, and TSV in the `_data` directory using `site.data`. It supports retrieving data nested in directories, files, and objects. https://jekyllrb.com/docs/datafiles/
> 
>      Get the data from the `total` field in `_data/coverage/coverage-summary.json` and assign it to a variable called `total`.
>    -->
>    {% assign total = site.data.coverage.coverage-summary.total %}
>    <!--
>      Jekyll uses includes to create reusable snippets of html code. Data can be passed through to the snippet using parameters. https://jekyllrb.com/docs/includes/
>    
>      Include the html snippet in `_includes/coverage-summary.html` with the parameters "main" as `branch` and the totals from the data as `total`.
>    -->
>    {% include coverage-summary.html branch="main" total=total %}
>
>    <!-- Playwright dashboard added earlier -->
>    <h3>Playwright</h3>
>    <!-- Get the data from `_data/playwright-reports/main.json` and assign it to a variable called `data`. -->
>    {% assign data = site.data.playwright-reports.main %}
>    <!-- Jekyll uses Liquid filters to provide helper functions. https://jekyllrb.com/docs/liquid/filters/ -->
>    <!--
>      Include the html snippet in `_includes/playwright-summary.html` with the parameters "main" as `branch`,
>      the data variable as `data`, and "/playwright-reports/main.html" as `url`.
>    -->
>    {% include playwright-summary.html branch="main" data=data url="/playwright-reports/main.html" %}
>  </div>
>
>  <div class="branch-reports">
>    <h2>Latest Reports from Branches</h2>
>    <!-- Include the html snippet from `_includes/playwright-branch-list.html` -->
>    {% include playwright-branch-list.html %}
>  </div>
></div>
>```

## Configure Styling

Open `_config.yml` to add the following to the `defaults`, which will apply our `coverage.css` styling to the coverage pages. Also add the `coverage.markdown` to the `header_pages`.

```yaml
#... previous configurations

# If you want to link only specific pages in your header, use this and add the path to the pages
# in order as they should show up.
header_pages:
  - coverage.markdown
  - playwright-reports.markdown # previously added

defaults:
	#... previous default configs
  -
    scope:
      path: "index.markdown"
    values:
      custom_css: [site,playwright,coverage] # added the playwright css in previous steps
  -
    scope:
      path: "coverage.markdown"
    values:
      custom_css: [site,coverage]
	#... playwright default configs
```