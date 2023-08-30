### Web crawling

The spider starts from an initial page and gathers all the urls. Each url is added in the `urls_to_visit` container.

It then repeats the process until the first container is emptied. When a page is successfully visited, the url is added to the `visited_urls` container.

### Page automation

If you want to automate certain steps on a single page or a group or different pages, use the `SinglePageAutomater`. The code written under the `run_actions` functions will be executed on each specified url.