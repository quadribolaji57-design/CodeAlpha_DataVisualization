# CodeAlpha Task 3: Data Visualization

Internship: CodeAlpha Data Analytics
Author: Odekunle Quadri Bolaji

## Objective
Turn the books dataset from Tasks 1 and 2 into a dashboard that answers one question: what drives the price of a book?

## Dashboard
![Books Catalogue Dashboard](dashboard.png)

## Data
1,000 books from [Books to Scrape](https://books.toscrape.com/), covering 50 categories, with title, category, price (£) and star rating. The data was collected in Task 1 and explored in Task 2.

## Tools
Tableau (Desktop Public Edition), Microsoft Excel

## What the Dashboard Shows
- **KPIs:** 1,000 books, average price £35.07, median price £35.98, 50 categories, and a catalogue value of £35,070.35 (the sum of all prices, one copy of each book)
- **Top 10 categories by number of books:** Nonfiction (110), Sequential Art (75) and Fiction (65) lead
- **Top 10 genres by average price:** Travel (£39.79) and Fantasy (£39.59) are highest, and the top 10 range from £35.45 to £39.79. Only genres with 10 or more books are compared
- **Distribution of book prices:** prices are spread evenly from £10 to £60, with 82 to 113 books in every £5 band
- **Price by star rating:** average price stays between £34.56 and £36.09 at every rating

## Key Findings
1. A few categories hold most of the books
2. Prices are spread evenly across £10 to £60
3. Star rating does not predict price (the correlation from Task 2 is about 0.03, close to zero)

## Design Choices
- Chart titles and the takeaways box state each finding, so the reader gets the message at a glance
- Bar charts start at zero, so small differences are not exaggerated
- Categories with fewer than 10 books are excluded from the price comparison, because an average of one book is not reliable
- The two non-genre categories ("Default" and "Add a comment") are excluded from the category charts
- The genre filter runs before the Top 10 filter (set as a context filter), so the Top 10 charts show a full 10 bars

## Limitations
The source is a practice website, so its ratings and prices may be assigned independently. These findings should not be applied to real bookstores.

## Files
- `dashboard.png`: exported dashboard image
- `BOOKS_DASHBOARD.twbx`: Tableau packaged workbook (includes the data)

## How to Open
Download `BOOKS_DASHBOARD.twbx` and open it in Tableau Public or Tableau Desktop.
