This document converts the provided Jupyter notebook content into a GitHub-ready Markdown file. It includes explanations for each code block and the overall process.

---

# NIST Data Harvesting Project

This project aims to harvest data from the National Institute of Standards and Technology (NIST) website, focusing on various categories like awards, blog posts, and projects.

## Setup and Initialization

This section imports the necessary Python libraries and sets up initial configurations.

```python
import requests
from bs4 import BeautifulSoup
import pandas as pd
from tqdm import tqdm
tqdm.pandas()
from concurrent.futures import ThreadPoolExecutor
import numpy as np
```

*   **`requests`**: Used for making HTTP requests to fetch web page content.
*   **`BeautifulSoup`**: A library for parsing HTML and XML documents, enabling us to extract data from web pages.
*   **`pandas`**: Essential for data manipulation and analysis, particularly for working with DataFrames.
*   **`tqdm`**: Provides progress bars for loops, making long-running processes more visually trackable.
*   **`ThreadPoolExecutor`**: Used for running multiple tasks concurrently, speeding up web scraping.
*   **`numpy`**: A fundamental package for scientific computing with Python.

```python
main_headers = {"User-Agent":'Mozilla/5.0 (Windows NT 10.0; WOW64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/109.0.0.0 Safari/537.36'}
```

This sets a common `User-Agent` header to mimic a web browser, which can help avoid being blocked by websites.

## Hardware Related Topics

A list of specific topic IDs related to hardware and electronics on the NIST website.

```python
hardware_values = [
    "248486",   # Electronics
    "248491",   # Electromagnetics
    "248526",   # Flexible electronics
    "248496",   # Magnetoelectronics
    "248501",   # Optoelectronics
    "249491",   # Organic electronics
    "248511",   # Semiconductors
    "248516",   # Sensors
    "248521",   # Superconducting electronics
    "2800831",  # Hardware for AI
    "248921",   # Robotics in manufacturing
    "2748456",  # Collaborative robots
    "2748461",  # Dexterous grasping
    "2748471",  # Manipulation
    "2748466",  # Mobility and industrial autonomous vehicles
    "2748486",  # Navigation / actuation / control
    "2748481",  # Sensing and perception
    "249141",   # Nanoelectronics
    "249151",   # Lithography
    "249156",   # Self-assembly
    "249261",   # Electron physics
]
```

This list of IDs will be used to construct URLs for querying the NIST website for specific topic areas.

```python
numbers = '&topic-area-fieldset%5B%5D='.join(i for i in hardware_values)
```

This line dynamically constructs a part of the URL by joining the `hardware_values` with the `&topic-area-fieldset%5B%5D=` string. This is used to create a query string for multiple topic selections.

The following is an example of how the constructed URL string would look:

```
https://www.nist.gov/awards/search?k=&tag=&topic-op=or&topic-area-fieldset%5B%5D=248486&topic-area-fieldset%5B%5D=248491&topic-area-fieldset%5B%5D=248526&topic-area-fieldset%5B%5D=248496&topic-area-fieldset%5B%5D=248501&topic-area-fieldset%5B%5D=249491&topic-area-fieldset%5B%5D=248511&topic-area-fieldset%5B%5D=248516&topic-area-fieldset%5B%5D=248521&topic-area-fieldset%5B%5D=2800831&topic-area-fieldset%5B%5D=248921&topic-area-fieldset%5B%5D=2748456&topic-area-fieldset%5B%5D=2748461&topic-area-fieldset%5B%5D=2748471&topic-area-fieldset%5B%5D=2748466&topic-area-fieldset%5B%5D=2748486&topic-area-fieldset%5B%5D=2748481&topic-area-fieldset%5B%5D=249141&topic-area-fieldset%5B%5D=249151&topic-area-fieldset%5B%5D=249156&topic-area-fieldset%5B%5D=249261
```

```python
f"https://www.nist.gov/awards/search?key=&topic-op=or&topic-area-fieldset%5B%5D={numbers}&page={0}"
```

This is an example of how a full URL for the NIST awards search page is constructed, including the dynamically generated `numbers` string for topic areas and the page number (in this case, page 0).

```python
sorted(hardware_values)
```

This simply sorts the `hardware_values` list alphabetically.

## Harvesting Award Data

This section defines a function to fetch award data from specific pages and then uses it to collect data.

```python
def harvest_data(page_num):
    url = f"https://www.nist.gov/awards/search?key=&topic-op=or&topic-area-fieldset%5B%5D={numbers}&page={page_num}"
    res = requests.get(url, headers=main_headers)
    soup = BeautifulSoup(res.text,'lxml')
    div_tag = soup.find('div',class_="views-element-container")
    page_data = [(i.text,i.find('a')['href'],page_num) for i in div_tag.find_all('h3')]

    return page_data
```

The `harvest_data` function takes a `page_num` as input, constructs the URL for the NIST awards search page, fetches the content, parses it with BeautifulSoup, and extracts the text and href from `h3` tags within a specific `div`. It returns a list of tuples, each containing the title, URL, and page number.

```python
data = harvest_data('16')
```

This line calls the `harvest_data` function to fetch data from page 16 of the NIST awards search results.

```python
data
```

This will display the `data` variable, showing the list of tuples containing the harvested award titles, URLs, and page number.

```python
len(data)
```

This shows the number of award entries found on page 16.

```python
1308/25
```

This calculation likely estimates the total number of pages needed, assuming there are 25 entries per page. The result (52.32) suggests that approximately 53 pages might be required to retrieve all relevant awards.

```python
colllect_all_details = []
for i in range(0,1):
    resutl = harvest_data(str(i))
    print((i,len(resutl)))
    colllect_all_details.extend(resutl)
```

This loop iterates through a small range of pages (only page 0 in this specific code) to demonstrate the data collection process. It calls `harvest_data` for each page, prints the page number and the count of items found, and extends the `colllect_all_details` list with the results. To collect all data, the range should be adjusted (e.g., `range(0, 53)` based on the previous calculation).

```python
publiactions = pd.DataFrame(colllect_all_details)
```

This converts the collected list of tuples into a pandas DataFrame.

```python
publiactions
```

This displays the `publiactions` DataFrame, showing the harvested award titles, URLs, and page numbers.

```python
publiactions.to_excel('awards front end title and url download.xlsx')
```

This saves the `publiactions` DataFrame to an Excel file named `awards front end title and url download.xlsx`.

## Harvesting Descriptions for Awards

This section reads the previously saved Excel file and then scrapes detailed descriptions for each award.

```python
input_df = pd.read_excel('/content/drive/MyDrive/Company Projects/Semianalysis/datas/publiactions front end title and url download.xlsx')
```

This line reads an Excel file into a pandas DataFrame. It assumes the file is located in a specific Google Drive path. **Note:** In a standard GitHub repository, this path would need to be adjusted or the file would be uploaded separately.

```python
input_df
```

This displays the `input_df` DataFrame, which contains the award titles and URLs.

```python
description_tags = ['p', 'div', 'span', 'section', 'aside', 'dl', 'label']
```

A list of HTML tags that are likely to contain descriptive text on web pages.

```python
def descript_harvest(perma):
  global bar
  url = f"https://www.nist.gov/{perma}"
  res = requests.get(url, headers=main_headers)
  soup = BeautifulSoup(res.text,'lxml')
  description_content = ''.join(str(i.get_text(separator=' ', strip=True)).strip('\n ').replace('\n',' ') for i in soup.findAll(description_tags) if len(i)>10)
  bar.update(1)
  return description_content,perma
```

The `descript_harvest` function takes a `perma` (which is expected to be a URL path) as input, constructs the full URL, fetches the page content, and then extracts text from the specified `description_tags`. It filters out elements that are too short and cleans up whitespace. It also updates a global progress bar (`bar`) and returns the extracted description and the original URL path.

```python
with ThreadPoolExecutor(max_workers=10) as executor:
    global bar
    bar = tqdm(total=len(input_df[1]))
    results = list(executor.map(descript_harvest, input_df[1]))
```

This block uses `ThreadPoolExecutor` to run the `descript_harvest` function concurrently for all the URLs (column `1` in `input_df`). A progress bar is initialized with the total number of URLs to be processed.

```python
input_df['description'],input_df['perma'] = zip(*results)
```

The results from the threaded execution (a list of tuples containing description and permalink) are unpacked and assigned to new columns named 'description' and 'perma' in the `input_df` DataFrame.

```python
input_df['description'].isna().sum()
```

This checks for and counts any missing (NaN) values in the 'description' column.

```python
input_df.to_excel('/content/drive/MyDrive/Company Projects/Semianalysis/datas/publiactions front end title and url with descriptions.xlsx')
```

This saves the DataFrame, now including the extracted descriptions, to a new Excel file.

```python

```

### Blog Post Harvest

This section focuses on harvesting data from the NIST Manufacturing Innovation Blog.

```python
options = [
    {"label": "3D Printing", "url": "/manufacturing-innovation-blog-categories/advanced-manufacturing/3d-printing"},
    {"label": "Advanced Manufacturing", "url": "/manufacturing-innovation-blog-categories/advanced-manufacturing"},
    {"label": "Innovation", "url": "/manufacturing-innovation-blog-categories/innovation"},
    {"label": "Manufacturing Day", "url": "/manufacturing-innovation-blog-categories/manufacturing-day"},
    {"label": "Marketing for Manufacturers", "url": "/manufacturing-innovation-blog-categories/marketing-manufacturers"},
    {"label": "Medical Devices", "url": "/manufacturing-innovation-blog-categories/advanced-manufacturing/medical-devices"},
    {"label": "Smart Manufacturing", "url": "/manufacturing-innovation-blog-categories/smart-manufacturing"},
    {"label": "Technology", "url": "/manufacturing-innovation-blog-categories/technology"},
    {"label": "Technology Driven Market Intelligence", "url": "/manufacturing-innovation-blog-categories/technology-driven-market-intelligence"},
    {"label": "Technology Scouting", "url": "/manufacturing-innovation-blog-categories/technology-scouting"}]
```

A list of dictionaries, where each dictionary contains a blog category label and its corresponding URL path.

```python
def harvest_data(loac):
    url = f"https://csrc.nist.gov{loac}"
    # print(url)
    res = requests.get(url, headers=main_headers)
    soup = BeautifulSoup(res.text,'lxml')
    div_tag = soup.find('div',class_="views-element-container")
    page_data = [(i.text,i.find('a')['href']) for i in div_tag.find_all('h3')]
    return page_data
```

This `harvest_data` function is similar to the one used for awards but targets the `csrc.nist.gov` domain and extracts `h3` tags for blog post titles and links.

```python
harvest_data(options[0]['url'])
```

This calls the `harvest_data` function for the first blog category ("3D Printing") to fetch its data.

```python
data_collect = [harvest_data(i['url']) for i in options]
```

This line iterates through all the `options` and calls `harvest_data` for each URL, collecting the results in `data_collect`.

```python
data_collect = [item for sublist in data_collect for item in sublist]
```

This flattens the `data_collect` list, which is a list of lists, into a single list of tuples.

```python
post_df = pd.DataFrame(data_collect)
```

This converts the flattened list of blog post data into a pandas DataFrame.

```python
post_df
```

This displays the `post_df` DataFrame, showing the blog post titles and URLs.

```python
with ThreadPoolExecutor(max_workers=10) as executor:
    global bar
    bar = tqdm(total=len(post_df[1]))
    results = list(executor.map(descript_harvest, post_df[1]))

post_df['descriptions'],post_df['perma'] = zip(*results)
```

Similar to the awards section, this uses `ThreadPoolExecutor` to concurrently scrape descriptions for each blog post URL using the `descript_harvest` function.

```python
post_df
```

This displays the `post_df` DataFrame, now including the scraped descriptions.

```python
post_df.to_excel('/content/drive/MyDrive/Company Projects/Semianalysis/datas/post front end title and url with descriptions.xlsx')
```

This saves the blog post data with descriptions to an Excel file.

#### Project

This section is dedicated to harvesting data related to NIST projects.

```python
def projest_detail_harvest(num):
    url = f"https://csrc.nist.gov/projects?sortBy-lg=relevance&ipp-lg=25&topics-lg=27491%7Cartificial+intelligence%2C27492%7Cbig+data%2C27494%7Cblockchain%2C27495%7Ccloud+%26+virtualization%2C27499%7Chardware%2C27714%7Ccircuits%2C27715%7Cpersonal+computers%2C27716%7Csensors%2C27498%7Cmobile%2C27500%7Cnetworks%2C27503%7Csmart+cards%2C27504%7Csoftware+%26+firmware%2C27459%7Ccybersecurity+framework%2C27464%7CInternet+of+Things%2C27471%7Caerospace&topicsMatch-lg=ANY&page={num}"
    # print(url)
    res = requests.get(url, headers=main_headers)
    soup = BeautifulSoup(res.text,'lxml')
    div_tag = soup.find('div',class_="search-results-list")
    page_data = [(i.text,i.find('a')['href']) for i in div_tag.find_all('h5')]
    return page_data
```

The `projest_detail_harvest` function fetches data from the NIST projects page, constructing a URL with specific topic filters and page numbers. It then parses the HTML and extracts project titles and links from `h5` tags.

```python
project_data = [projest_detail_harvest(i) for i in range(1,3)]
```

This line calls `projest_detail_harvest` for page 1 and page 2 of the projects section.

```python
project_data
```

This displays the `project_data`, which is a list of lists containing project titles and URLs.

```python
project_data_out = [(item[0].strip('\n'),item[1]) for sublist in project_data for item in sublist]
```

This flattens `project_data` and cleans up leading/trailing newlines from the project titles.

```python
project_df = pd.DataFrame(project_data_out)
```

This converts the processed project data into a pandas DataFrame.

```python
project_df
```

This displays the `project_df` DataFrame, showing project titles and URLs.

```python
with ThreadPoolExecutor(max_workers=10) as executor:
    global bar
    bar = tqdm(total=len(project_df[1]))
    results = list(executor.map(descript_harvest, project_df[1]))

project_df['descriptions'],project_df['perma'] = zip(*results)
```

This section concurrently scrapes descriptions for each project using the `descript_harvest` function and updates the `project_df` DataFrame.

```python
project_df.to_excel('/content/drive/MyDrive/Company Projects/Semianalysis/datas/project front end title and url with descriptions.xlsx')
```

This saves the project data with descriptions to an Excel file.

### Project (Second Harvest)

This section seems to be a second attempt or a different approach to harvesting project-related data.

```python
res = "https://www.nist.gov/laboratories/projects-programs?k=&tag=&topic-op=or&topic-area-fieldset%5B%5D=&status=All"
```

This line defines a base URL for a different section of NIST's projects/programs.

```python
numbers = '&topic-area-fieldset%5B%5D='.join(i for i in hardware_values)
```

This regenerates the `numbers` string using the `hardware_values`, implying this harvest will also focus on hardware-related projects.

```python

```

An empty code block.

```python
def projest2_detail_harvest(num):
    url = f"https://www.nist.gov/laboratories/projects-programs?k=&tag=&topic-op=or&topic-area-fieldset%5B%5D={numbers}&status=All&page={num}"
    # print(url)
    res = requests.get(url, headers=main_headers)
    soup = BeautifulSoup(res.text,'lxml')
    div_tag = soup.find('div',class_="views-element-container")
    page_data = [(i.text,i.find('a')['href'],num) for i in div_tag.find_all('h3')]
    return page_data
```

The `projest2_detail_harvest` function fetches data from the `/laboratories/projects-programs` page, using the `hardware_values` to filter and iterating through pages. It extracts titles, URLs, and the page number from `h3` tags.

```python
projest2_detail_harvest('0')
```

This calls the function to fetch data from page 0 of this project/program section.

```python
project2_data = [projest2_detail_harvest(i) for i in range(0,10)]
project2_data_out = [(item[0].strip('\n'),item[1]) for sublist in project2_data for item in sublist]
project2_df = pd.DataFrame(project2_data_out)
```

This section collects data from the first 10 pages of this project/program section, flattens the results, cleans them, and converts them into a DataFrame.

```python
project2_df
```

This displays the `project2_df` DataFrame containing project/program titles and URLs.

```python
with ThreadPoolExecutor(max_workers=10) as executor:
    global bar
    bar = tqdm(total=len(project2_df[1]))
    results = list(executor.map(descript_harvest, project2_df[1]))

project2_df['descriptions'],project2_df['perma'] = zip(*results)
```

This concurrently scrapes descriptions for each project/program and updates the `project2_df` DataFrame.

```python
project2_df
```

This displays the `project2_df` DataFrame, now including the scraped descriptions.

```python
project2_df.to_excel('/content/drive/MyDrive/Company Projects/Semianalysis/datas/project-program front end title and url with descriptions.xlsx')
```

This saves the project/program data with descriptions to an Excel file.

### Concat

This final section consolidates all the harvested data into a single DataFrame and saves it.

```python
list_files = [
    "project-program front end title and url with descriptions.xlsx",
    "project front end title and url with descriptions.xlsx",
    "post front end title and url with descriptions.xlsx",
    "awards front end title and url with descriptions.xlsx",
    "publiactions front end title and url with descriptions.xlsx",
    "news and events front end title and url with descriptions.xlsx",
]
```

A list of the Excel file names that were previously generated and saved. **Note:** The file `"news and events front end title and url with descriptions.xlsx"` was not explicitly created in the provided notebook snippet, but is included here.

```python
path = "/content/drive/MyDrive/Company Projects/Semianalysis/datas/"
```

The base path where the Excel files are located.

```python
tags = [
    'project-highlights',   # For 'project-program'
    'current-projects',     # For 'project'
    'recent-posts',         # For 'post'
    'achievements',         # For 'awards'
    'publications',         # For 'publications'
    'news-events'           # For 'news and events'
]
```

A list of category tags corresponding to each file in `list_files`.

```python
final_df = []
for i in list_files:
    df = pd.read_excel(f'{path}{i}').drop(columns=['Unnamed: 0']).rename(columns={'0':'title','1':'perma','description':'descriptions'})
    df['category'] = tags[list_files.index(i)]
    final_df.append(df)
```

This loop reads each Excel file, drops an unnecessary 'Unnamed: 0' column, renames columns to be consistent (`title`, `perma`, `descriptions`), and adds a new 'category' column based on the `tags` list. The processed DataFrames are collected in `final_df`.

```python
list_files.index("news and events front end title and url with descriptions.xlsx")
```

This finds the index of the "news and events" file in the `list_files` to ensure the correct tag is assigned.

```python
final_df = pd.concat(final_df)
```

This concatenates all the DataFrames in the `final_df` list into a single, large DataFrame.

```python
final_mdf = final_df[[0, 1, 'descriptions', 'perma','category']]
```

This selects specific columns from the concatenated DataFrame. **Note:** The column indexing `0` and `1` might refer to the original column names before renaming in the loop. It would be safer to use the renamed column names if they were consistently applied.

```python
final_mdf.columns = ['title', 'url', 'descriptions', 'perma','category']
```

This renames the columns of `final_mdf` to a standardized set: 'title', 'url', 'descriptions', 'perma', and 'category'.

```python
final_mdf['category'].unique()
```

This displays the unique categories present in the final consolidated DataFrame, confirming that the categorization was applied correctly.

```python
final_mdf.to_excel('/content/drive/MyDrive/Company Projects/Semianalysis/datas/Final Hardware Related Article Harvested From nist.gov Output File 07-08-2024.xlsx')
```

This saves the final consolidated and categorized DataFrame to a new Excel file, named with a date.

```python
test_df = pd.read_excel(f'{path}{list_files[-1]}')
```

This reads the *last* file listed in `list_files` (which is `"news and events front end title and url with descriptions.xlsx"`) into a DataFrame named `test_df` for verification.

```python
test_df
```

This displays the `test_df` DataFrame, likely to show the structure of the last processed file.

```python

```

An empty code block.

---

---

This notebook scrapes data from the SemiAnalysis website, specifically focusing on their archive. It retrieves posts through an API and by parsing the HTML of the archive page. The extracted data includes post details like title, URL, and description, and then a more detailed description is fetched from each post's canonical URL. Finally, the combined data is saved to an Excel file.

Here's the content converted to GitHub-ready Markdown:

```markdown
# SemiAnalysis Data Harvester

This script is designed to harvest data from the SemiAnalysis website. It utilizes both their API for fetching recent posts and web scraping for additional details. The script extracts information about articles, processes it, and saves the compiled data into an Excel file.

## Setup and Imports

First, we import all the necessary libraries for data manipulation, web requests, HTML parsing, and asynchronous operations.

```python
import pandas as pd
from bs4 import BeautifulSoup
import requests
from tqdm import tqdm
from datetime import datetime as dattim
from urllib.parse import quote
import time
import datetime as dt
import re
import pytz

import asyncio
import aiohttp
import nest_asyncio
from concurrent.futures import ThreadPoolExecutor
nest_asyncio.apply()

tqdm.pandas()

def get_current_time():
  """Returns the current time in Kolkata timezone formatted as DD-MM-YYYY_HH-MM-SS."""
  return dattim.now(pytz.timezone('Asia/Kolkata')).strftime('%d-%m-%Y_%H-%M-%S')

# Alias the time function to avoid conflict with the built-in time module
time = get_current_time
```

## Configuration

We define a `headers` dictionary to mimic a browser request, which can help in avoiding being blocked by websites.

```python
headers = {"User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/108.0.0.0 Safari/537.36"}
```

## API Data Extraction

This function fetches data from the SemiAnalysis API. It takes an `offset` parameter to control pagination and retrieves a batch of posts.

```python
def extract_api_data(load_num):
  """
  Fetches data from the SemiAnalysis API.

  Args:
    load_num: The offset to use for API pagination.

  Returns:
    A list of dictionaries representing the posts, or a list with an error indicator.
  """
  try:
    res = requests.get(f'https://www.semianalysis.com/api/v1/archive?sort=new&search=&offset={load_num}&limit=12', headers=headers)
    data_collect = res.json()
  except Exception as e:
    print(f"Error fetching data from API at offset {load_num}: {e}")
    data_collect = [{'id': 'error'}]
  return data_collect
```

We make an initial call to `extract_api_data` to test it.

```python
data = extract_api_data(215)
```

Now, we generate a list of offsets to fetch data for, starting from an offset of 12 and incrementing by 12, up to an offset of 204. This suggests we are fetching multiple pages of data from the API.

```python
load_num_list = list(range(12, 204 + 12, 12))
```

We then iterate through this list, calling `extract_api_data` for each offset and collecting the results. A progress bar (`tqdm`) is used to show the harvesting progress.

```python
collect_data = []
bar = tqdm(total=len(load_num_list), desc="Harvesting from API")
for i in load_num_list:
  collect_data.append(extract_api_data(i))
  bar.update(1)
```

The `collect_data` variable now contains a list of lists, where each inner list is the data from one API call. We flatten this into a single list of dictionaries.

```python
collect_data1 = []
for data_batch in collect_data:
  try:
    for post_data in data_batch:
      collect_data1.append(post_data)
  except TypeError:
    # Handle cases where data_batch might not be iterable (e.g., if an error occurred)
    pass
```

This flattened list is then converted into a Pandas DataFrame.

```python
collect_data_df = pd.json_normalize(collect_data1)
```

We can check the number of posts collected from the API.

```python
print(f"Number of posts collected from API: {len(collect_data1)}")
```

## Web Scraping Data Extraction

Next, we fetch the main archive page and parse its HTML to extract data embedded within a script tag. This is a common technique when direct API access is limited or not comprehensive.

```python
res = requests.get('https://www.semianalysis.com/archive?sort=new', headers=headers)
soup = BeautifulSoup(res.text, 'html.parser')

# Define Python keywords to be used for eval safely
false = False
true = True
null = None

# Extract the JSON data from the script tag
# The data is typically embedded as a string argument to a JavaScript function
json_raw_data_str = str(soup.findAll('script')[2].text)
json_data_list = json_raw_data_str.split('("')[1].split('")')[0].replace('\\', '')
json_raw_data = eval(json_data_list)

# Normalize the 'newPosts' data into a DataFrame
balnce_data = pd.json_normalize(json_raw_data['newPosts'])
```

We select relevant columns from the scraped data.

```python
balnce_data_DF = balnce_data[['id', 'publication_id', 'title', 'social_title', 'canonical_url', 'subtitle', 'description', 'truncated_body_text']]
```

We also select the same relevant columns from the API-collected data.

```python
collect_data_DF = collect_data_df[['id', 'publication_id', 'title', 'social_title', 'canonical_url', 'subtitle', 'description', 'truncated_body_text']]
```

Now, we concatenate the DataFrames from both sources into a single `final_mdf`.

```python
final_mdf = pd.concat([balnce_data_DF, collect_data_DF])
```

The `final_mdf` now contains a combined dataset from both the API and web scraping.

```python
# Displaying the head of the combined DataFrame (optional)
# print(final_mdf.head())
```

## Extracting Long Descriptions

For each article, we want to extract a more detailed description. This is done by visiting the `canonical_url` and parsing the content.

```python
def descriptions_content(url):
  """
  Fetches the detailed content from a given URL.

  Args:
    url: The canonical URL of the article.

  Returns:
    The text content of the article's main description div, or None if an error occurs.
  """
  if not url:
    return None
  try:
    res = requests.get(url, headers=headers)
    soup = BeautifulSoup(res.text, 'html.parser')
    # Assuming the main content is within a div with class "available-content"
    content_div = soup.find('div', class_="available-content")
    if content_div:
      return content_div.text
    else:
      # Fallback if the class is different or content not found
      print(f"Warning: 'available-content' class not found for URL: {url}")
      return None
  except Exception as e:
    print(f"Error fetching content from {url}: {e}")
    return None
```

We apply this function to the `canonical_url` column of our `final_mdf` to create a new `long_description` column. `progress_apply` is used for a progress bar.

```python
print("Extracting long descriptions for the first time...")
final_mdf['long_description'] = final_mdf['canonical_url'].progress_apply(descriptions_content)
```

We then separate the DataFrame into two parts: `collect_df` containing posts with extracted long descriptions, and `miss_df` containing posts where the extraction failed.

```python
collect_df = final_mdf[final_mdf['long_description'].notna()]
miss_df = final_mdf[final_mdf['long_description'].isna()]
```

It's common for some URLs to fail on the first attempt due to various reasons (e.g., temporary network issues). We attempt to re-fetch the descriptions for the posts that initially failed.

```python
if not miss_df.empty:
  print("Retrying to extract long descriptions for missing entries...")
  miss_df['long_description'] = miss_df['canonical_url'].progress_apply(descriptions_content)
```

Finally, we concatenate the two DataFrames again to get the complete dataset with all successfully extracted long descriptions.

```python
final_outdf = pd.concat([collect_df, miss_df])
```

## Saving the Data

The compiled data is saved to an Excel file. The filename includes a timestamp to ensure uniqueness and organization.

```python
# Construct the output filename with a timestamp
output_filename = f'/content/drive/MyDrive/Company Projects/Semianalysis/datas/Final hardware details Harvested from semi-analysis.{time()}.xlsx'

try:
  final_outdf.to_excel(output_filename, index=False)
  print(f"Successfully saved harvested data to: {output_filename}")
except Exception as e:
  print(f"Error saving data to Excel: {e}")
```

```

```
```

```
```