Kryptone is a web scraping framework designed for marketers, leveraging the Selenium library for efficient web crawling and data extraction.

## Getting started

To begin using Kryptone, initialize a new project with the following command:

```python
python -m kryptone start_project my_project_name
```
This command generates the following project structure:

```bash
├── project
│   ├── media
│   │   ├── /**/*.json
│   │   ├── /**/*.jpeg
│   ├── cache.json
│   ├── kryptone.log
│   ├── manage.py
│   ├── models.py
│   ├── settings.py
│   └── spiders.py
```

Projects are self-contained, allowing for the organization of spiders and data collection methods.

## Crawling a website

To initiate a crawl, define an entry point URL from which the spider will begin gathering data. There are several methods for providing this URL:

__Using `start_url`:__

```python
from kryptone.base import SiteCrawler

class MyWebscrapper(SiteCrawler):
    start_url = 'http://example.com'
```

__Using Meta.start_urls without a file:__

```python
from kryptone.base import SiteCrawler

class MyWebscrapper(SiteCrawler):
    class Meta:
        start_urls = ['http://example.com']
```

__Using a file loader:__

```python
from kryptone.base import SiteCrawler
from kryptone.utils.file_readers import LoadStartUrls

class MyWebscrapper(SiteCrawler):
    class Meta:
        start_urls = LoadStartUrls()
```

By default, `LoadStartUrls` expects a file named `start_urls.csv`.

## Page actions

Upon visiting a page, the spider can perform various actions.

### Post navigation actions

These actions occur immediately after the spider visits a page. Examples include clicking a cookie consent button.

```python
from kryptone.base import BaseCrawler

class MyWebscrapper(BaseCrawler):
    start_url = 'http://example.com'

    def post_navigation_actions(self, **kwargs):
        self.click_consent_button(element_id='button')
```

### Before next page actions

Actions executed before navigating to the next page.


### Current page actions

These actions are executed on the current page. It will execute logic within this method for every visited page.

```python
from kryptone.base import SiteCrawler

class MyWebscrapper(BaseCrawler):
    start_url = 'http://example.com'

    def current_page_actions(self, current_url, **kwargs):
        # Do something here
        pass
```

### Conditional page actions

Conditional page actions can be run using the `current_url` which is an instance of `kryptone.utils.URL`. See [utilities](https://github.com/Zadigo/kryptone/wiki/Utilities#url).