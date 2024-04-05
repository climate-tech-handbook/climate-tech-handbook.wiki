# Pre requisite
1. Python3 environment and pip installed
2. Install packages with pip3
```
pip3 install requests
pip3 install beautifulsoup4
pip3 install selenium

brew install --cask chromedriver
```

# Code instructions
- ## Step 1 

Automates the process of loading all available content on a specific webpage by repeatedly clicking the "Load More" button, then collects and returns URLs from specific links found on the final, fully-loaded page.

Before run the script, update your save directory by replacing `SAVE_DIR = 'your_save_dir'`.
The code will create a folder automatically.

You can run single cells by clicking the run button.
![image](https://github.com/climate-tech-handbook/climate-tech-handbook/assets/97133994/84e9b011-d531-43a8-9899-9defd798a7d1)


The script click the read more button by itself of each podcast, then enter the page to get the specific links of each episode.
![image](https://github.com/climate-tech-handbook/climate-tech-handbook/assets/97133994/6347b9ec-880b-4af4-a429-38ad63ffdc29)

The specific episode link looks like this: _https://www.mcjcollective.com/my-climate-journey-podcast/peter-fiske_

Then we store all the episodes links as a array, name it `read_more_links`, which are used in the next step.

- ## Step 2 
- After we got all the links, we are going to use beautiful soup to extract the content from the website.
- There are two ways to store the file, .txt and .csv, choose as you want.

- ## Step 3
Extract the audio link through specific episodes.
We use `podcast_data` to store all the audio links.

# This is for personal researching and learning.

