### Web crawling

The spider starts from an initial page and gathers all the urls. Each url is added in the `urls_to_visit` container.

It then repeats the process until the first container is emptied. When a page is successfully visited, the url is added to the `visited_urls` container.