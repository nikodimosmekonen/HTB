#### `After spidering inlanefreight.com, identify the location where future reports will be stored. Respond with the full domain, e.g., files.inlanefreight.com.`

```shell-session
pip3 install scrapy
```


```
wget -O ReconSpider.zip https://academy.hackthebox.com/storage/modules/144/ReconSpider.v1.2.zip
python ./ReconSpider.py http://inlanefreight.com
```

```shell
cat result.json

{
....SNIP....
	
"comments": [
        "<!-- Logo -->",
        "<!--Sidebar Area-->",
        "<!-- /navbar-toggle -->",
        "<!-- TO-DO: change the location of future reports to inlanefreight-comp133.s3.amazonaws.htb -->",
        "<!-- /Navigation -->",
        "<!-- Navigation -->",
        "<!-- Blog Area -->",
        "<!-- /Right nav -->",
        "<!-- Right nav -->",
        "<!--/overlay-->",
        "<!-- #secondary -->",
        "<!-- change Jeremy's email to jeremy-ceo@inlanefreight.com -->",
        "<!--==================== transportex-FOOTER AREA ====================-->",
        "<!-- #masthead -->",
        "<!--==================== TOP BAR ====================-->",
        "<!--==================== feature-product ====================-->",
        "<!-- navbar-toggle -->",
        "<!--\nSkip to content<div class=\"wrapper\">\n<header class=\"transportex-trhead\">\n\t<!--==================== Header ====================-->"
    ]
}
```
