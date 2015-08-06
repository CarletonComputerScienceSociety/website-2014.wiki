# How-To: Update News of the CCSS website

**IMPORTANT: This information specifically pertains to version 2 of this website**

**As of August 5th, 2015 version 2 has not yet been deployed**

## Step 1: Write your article

As the parser for news articles built into the website only parses markdown syntax, you will need to write your articles in markdown. This will delightfully style your news article to look like the rest of the website when you add it to the news queue!

If you are not familiar with Markdown syntax check out this handy [reference](http://daringfireball.net/projects/markdown/syntax)

Once you have written your article in markdown syntax and saved it, you may proceed to the next step.

*Note*: To embed an image in your article use the standard markdown syntax `![Alt text](path/to/img.jpg)` but when you do so, the correct path is always in this form (if not a web image) `![Alt text](/assets/images/<my_img>.<extension>)`

## Step 2: Fork or Clone this project

If you are not familiar with git the rest of this guide is likely to be quite challenging. It is highly recommended that you familiarize yourself with git basics and follow the [[Getting Started]] page on this wiki if you are not familiar with git.

If you are familiar with git, continue. If not, after writing your news article, contact the appropriate CCSS Director (or designate) by email and attach your article and relevant images for review. If deemed appropriate they will be added to the website post-haste.

If you have write access to this project clone and prep the project then continue to the next step.

If you do not have write access to this project, fork the project, clone it onto your machine, prep it and then continue to the next step.

## Step 3: Add your article and any image resources

Navigate to the `<project>/client/assets` directory in the project. Copy your article (**after ensuring no name clashes**) into the `articles/` directory and any images the article has embedded (that aren't web-sourced) into the `images/` directory (**again ensuring no name clashes**).

## Step 4: Display your article on the site

Next navigate to the `<project>/client/app/news/` directory and open `news.html` in a text editor. Find the `<div class="news-articles">` tag. 

In the unordered list inside, add a new list item element in the position you wish your new news article displayed (they are displayed in first-to-last order).

Add a new a new tag inside your list item: `<ccss-news></ccss-news>`. This is an angular directive designed for this website. Adding the correct attributes to the tag will make your news article display.

The 3 fields a `<ccss-news>` directive supports are:
- 'author' (Displays the author of the article with a specialized style. Recommended if not general news.)
- 'published'  (The date the article was written and/or published. Always recommended)
- 'article' (The path to the article markdown file you saved. Must always be in the form `/assets/articles/<my_article_file>`. Always required for functionality)

## Step 5: Commit your new and changed files to the project

Use `git add` to include your article file(s), image file(s), and the updated version of `news.html`. Commit the changes.

If you have write access to the repository, push the changes upstream. If you do not have write access, make a pull request to have them included.

## Step 6: Contact the Sys. Admin.

Contact the CCSS System Administrator (or designate) by email noting your update(s) and ask them to deploy with the most recent news.