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

You need to define an entry-point from which the spider will start gathering urls. Once the urls added to the urls to visit, it will move to the next page after the waiting time has completed.

There are three different ways to provide a starting url to the spider. The first method is using `start_url`:

```python
from kryptone.base import SiteCrawler

class MyWebscrapper(SiteCrawler):
    start_url = 'http://example.com'
```

The second method is using the `Meta.start_urls` without a file:

```python
from kryptone.base import SiteCrawler

class MyWebscrapper(SiteCrawler):
    class Meta:
        start_urls = ['http://example.com']
```

And the final method is using a file loader:

```python
from kryptone.base import SiteCrawler
from kryptone.utils.file_readers import LoadStartUrls

class MyWebscrapper(SiteCrawler):
    class Meta:
        start_urls = LoadStartUrls()
```

By default, it expects a `start_urls.csv` file.

## Page actions

Once the spider visits a page, two types of actions can be performed: `post_navigation_actions`, `before_next_page_actions` and `current_page_actions`.

### Post navigation actions

A post navigation action is an action that is executed immediately after the robot has visited a specific page. For instance, clicking a cookie consent button on a banner can be considered a post navigation action.

```python
from kryptone.base import BaseCrawler

class MyWebscrapper(BaseCrawler):
    start_url = 'http://example.com'

    def post_navigation_actions(self, **kwargs):
        self.click_consent_button(element_id='button')
```

### Before next page actions

A before next page action is an action that is executed before the spider leaves the current page to move to the next one.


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