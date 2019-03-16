Welcome to the Network-Analyzer-VLabs wiki!




**16/03/19**

* Getting all static files with **w-get**
The below wget command will download all HTML pages for a given website and all of the local assets (CSS/JS/etc) needed to correctly display the pages.

`wget \`
     `--recursive \`
     `--no-clobber \`
     `--page-requisites \`
     `--html-extension \`
     `--convert-links \`
     `--restrict-file-names=windows \`
     `--domains example.com \`
         `www.example.com`

* New tool discovered - Locust

An alternative to using J-Meter.

Approach: Dynamic using Locust and fetching static assets ( Js, css files ) using BeautifulSoup

https://tag1consulting.com/blog/drupal-loadtest-locust