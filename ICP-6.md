Welcome to ICP 6
This ICP is about SOLR (Lucene)

We implemented multiple search queries on different Dataset.
One of them was a Film Dataset where as the other was a Book Dataset.

But Before Going into the task, we need to discuss different fields of a Solr taskbar.

**defType**	This selects the query parser, with the three most common being 1) lucene, 2) dismax and 3) edismax.	lucene

**q**	This is where you enter search terms	*.*

**fq**	This is used to set a filter query which creates a cache of potential sub-queries. So if your user will look at more granular information it helps with speed to identify the fields ahead of time so the results are ready in cache.	none

**sort**	Here you enter how you would like results stored with common options being asc or desc for ascending and descending.	desc

**start,rows**	The start,rows parameters are used like a search in Google that provides the top 10 results by default and allows you to resubmit the query to find the next 10 results. So think of it as a way to paginate query results. The 0 starts at the first record and 10 shows 10 records, or rows.	0,10

**fl**	The field list parameter limits the results to a specific list of fields. In order for them to show up the schema must have one of two settings for the field: 1) stored="true" or 2) docValues="true". Multiple fields can be selected and are separated by commas or spaces. You can also return the score given as a measure of the relevance of the search results. A * shows all stored fields.	*

**df**	In the default field parameter you could enter a specific field you would like Solr to search. In our case, the default search field is the Copy Field we created called _text_.	_text_

**Raw Query Parameters**	The Raw Query Parameters section is for advanced use, like for query debugging.	none

**wt**	The wt parameter selects one of 6 popular Response Writers with output customized for 1) json, 2) xml, 3) python, 4) ruby, 5) php, 6) csv. There are another 16 that can be input from the command line.


Now since we know what each field means.
lets implement some queries for the ICP.
The Queries are implemented for Each Dataset.

## Proximity Search
_Books:_
![](https://github.com/srkhvx/Big-Data-Programming/blob/ICP-7/ProximitySearchBooks.JPG)

_Films:_
![](https://github.com/srkhvx/Big-Data-Programming/blob/ICP-7/ProximitySearchFilmsJPG.JPG)

## Range Query
_Books:_
![](https://github.com/srkhvx/Big-Data-Programming/blob/ICP-7/RangeBooks.JPG)

_Films:_
![](https://github.com/srkhvx/Big-Data-Programming/blob/ICP-7/RangeFilms.JPG)

## Relevance Score:
_Books:_
![](https://github.com/srkhvx/Big-Data-Programming/blob/ICP-7/RelevanceScoreBooks.JPG)
And Somewhat Relevant:
![](https://github.com/srkhvx/Big-Data-Programming/blob/ICP-7/SomewhatRelevantBooks.JPG)

_Films:_
![](https://github.com/srkhvx/Big-Data-Programming/blob/ICP-7/RelevanceScoreFilms.JPG)
And Somewhat Relevant:
![](https://github.com/srkhvx/Big-Data-Programming/blob/ICP-7/SomewhatRelevantFilms.JPG)

## Wild Card for Books:
_Books:_
![](https://github.com/srkhvx/Big-Data-Programming/blob/ICP-7/WildCardBooks.JPG)

_Films:_
![](https://github.com/srkhvx/Big-Data-Programming/blob/ICP-7/WildCardFilms.JPG)

## Fuzzy Search:
![](https://github.com/srkhvx/Big-Data-Programming/blob/ICP-7/fuzzy.PNG)