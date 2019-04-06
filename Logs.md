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

**17/03/19**

* Successfully tested the capacity of http://sm-nitk.vlabs.ac.in/ manually varying the number of users connected to determine the maximum load possible. Viewed the results of the analysis on the default interface of locustio.

**18/03/19**

* Shifted to CLI interface of locustio instead of the flask app gui. Produced output in the form of a CSV file.

* A bash script loop automated the process of calling the CLI commands, varying the host url, loaded from a urls.txt file. The number of users to be tested with is also varied with a step of 50 users in each iteration.

**19/03/19**

* Trying to incorporate event handlers to be triggered when requests are failing beyond a threshold thus determining when the capacity of the network is saturated.

* Trying to load the CSV files generated in each iteration into GUI. 

**21/03/19**

* Demonstrated work on desktop to Pruthviraj sir. Conducted a few tests and logged observations.
* Requirement of listing IPs of all users connected.

**22/03/19**

* Facing issues with getting locustio working on Rpi.

**23/03/19**
* Upgraded pip after getting files locally.
* locustio finally working on Rpi
* https://tag1consulting.com/blog/distributed-load-testing-locust might help with IP spoonfing with locustio.
* http://www.softwareqatest.com/qatweb1_example.html lots of alternatives.

**30/03/19**
* Different IP requirement could not be figured out with locust.

**30/03/19**
* Trying out other tools such as jmeter.

**01/03/18**
* JMeter is promising. Have tried a simple test and works with threads. Threads not as efficient as locustio as it is not call back based.
https://www.blazemeter.com/blog/how-to-send-jmeter-requests-from-different-ips
https://www.blazemeter.com/blog/using-ip-spoofing-simulate-requests-different-ip-addresses-jmeter

**02/03/18**
* Assign multiple IP Addrs to linux
https://www.unixmen.com/assign-multiple-ip-addresses-to-one-interface-on-ubuntu-15-10/

**03/03/18**
* How to go about simulating real user(browser) behaviour on jmeter ( was taken care of while using locustio )
https://www.blazemeter.com/blog/web-testing-jmeter-how-properly-handle-embedded-resources-html-responses

* https://guide.blazemeter.com/hc/en-us/articles/206733719-How-to-make-JMeter-behave-more-like-a-real-browser

**04/03/18**
* Jmeter is not asynch like locustio. Will cause issues when simulating large no. of users. https://www.blazemeter.com/blog/what%E2%80%99s-the-max-number-of-users-you-can-test-on-jmeter
* https://pypi.org/project/netifaces/ Python package to get IP address /Mask etc