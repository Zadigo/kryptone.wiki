Kryptone is a web scapper dedicated to marketers and wrapped around the Selenium library.

## Starting a project

The easiest way to use Kryptone is by starting a project through `python -m kryptone start_project my_project_name`. You can read the hierarchy of a base project below.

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

Projects are self contained in order to efficiently separate each crawling methods. Though a project can contain multiple spiders, it is advised to regroup your spiders by theme in order to organize the massive amount of data that could be collected through one or multiple runs.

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

Once the spider visits a page, two types of actions can be performed on the page: `post_visit_actions` and `run_actions`.

`post_visit_actions` are actions performed just after the spider has visited a page. For instance, say you need to click on cookie consent screen immediately after visiting a page, you could do the following.

### Post visit actions

A post visit action is an action that is executed immediately after the robot has visited a specific page. For instance, clicking a cookie consent button on a banner can be considered a post visit action.

```python
from kryptone.base import BaseCrawler

class MyWebscrapper(BaseCrawler):
    start_url = 'http://example.com'

    def post_visit_actions(self, **kwargs):
        self.click_consent_button(element_id='button')
```

### User defined actions

These actions are executed once all urls are gathered on the page and before the robot is ready to move to a different one. It will execute logic within this method on every page.

```python
from kryptone.base import SiteCrawler

class MyWebscrapper(BaseCrawler):
    start_url = 'http://example.com'

    def run_actions(self, current_url, **kwargs):
        # Do something here
        pass
```

### Conditional page actions

Conditional page actions can be run using the `current_url` which is an instance of `kryptone.utils.URL`. See [utilities](https://github.com/Zadigo/kryptone/wiki/Utilities#url).