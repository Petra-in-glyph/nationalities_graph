This document is a segment from my own end-of-year dashboard based on my tsv export from LibraryThing.

In my own code, I extract author nationalities from my tags: I tag works with "french literature" or "danish literature". But this code uses only the [author nationalities](https://www.librarything.com/stats/MEMBERNAME/nationality) and the [author gender](https://www.librarything.com/stats/Petroglyph/gender) pages from the Charts & Graphs section.

In order for this file to work:

* You need to have R installed, and, preferably, RStudio. You need a way to run an RMarkdown file.
* It assumes that you have a file called "ltcat.tsv", which is your raw tsv export from LT
* It also assumes you have a file called "lt_primary_author.tsv", which contains three columns: "author", "country" and "gender".
* This RMarkdown file, "ltcat.tsv" and "lt_primary_author.tsv" are in the same directory

What this code does is:

* There is a bit of code in the setup chunk that checks whether you have the necessary packages installed and, if not, installs them for you. You may want to install them manually, I suppose. I think all packages exist for the most recent version of R.
* The code then prepares the tsv export for analysis and adds a column called "last.year.read", which takes the first four characters from the date.read column and which is formatted YYYY.
* It then creates a data frame for that year and generates a few world maps / continent maps comparing the current year with the entire LT catalogue. The results are presented in a dashboard created with flexdashboard.

The "current year" value can be changed in line 15.
