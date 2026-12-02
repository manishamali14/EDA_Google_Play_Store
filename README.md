# Google Play Store App Insights

## About the Project

This is my EDA project on the Google Play Store dataset. The idea is that I'm working as a data analyst for a company that makes mobile apps, and they want to know what makes an app successful before they build their next one.

I cleaned the data, explored it and answered 25 questions (basic, medium and advanced) given in the project brief. Mostly I was trying to find out which categories do well, what affects ratings and whether things like size and price make a difference to installs.

## Requirements

The brief asked me to:

1. Clean the data (missing values, data types, duplicates, text and dates)
2. Look at success metrics like rating, installs and reviews
3. Find the best performing categories and see how size and price affect apps
4. Do sentiment analysis on user reviews
5. Show the results with charts and give recommendations

## Dataset

I used the Google Play Store dataset from Kaggle. It has two files:

**googleplaystore.csv** with 10,841 apps and details like category, rating, reviews, size, installs, price, content rating, genres and last updated date.

**googleplaystore_user_reviews.csv** with 64,295 user reviews along with their sentiment and polarity.

## Tools Used

Python, Pandas, NumPy, Matplotlib, Seaborn and TextBlob. I wrote and ran everything in a Kaggle notebook.

## What I Did

**Understanding the data.** First I loaded both files and checked the columns, types and missing values. A lot of columns that should be numbers (Installs, Price, Size) were actually stored as text, so I knew cleaning would take some time.

**Cleaning.** One row was broken because its values had shifted into the wrong columns, so I removed it. Then I dropped the exact duplicate rows, which were 483, and was left with 10,357 rows. After that I converted Installs, Price, Reviews and Size into numbers, changed Last Updated into a date and cleaned up the category names (ART_AND_DESIGN became Art & Design and so on).

The trickiest part for me was the Size column because it had values in MB, values in KB and also "Varies with device", so I had to handle each one separately.

**Missing values.** Only one app was missing Type, and since its price was 0 I filled it as Free. The version columns got "Unknown" because I didn't use them anyway. I decided not to fill Rating because 593 of those apps have zero reviews, so they were never really rated. Filling them with the average would have just made up ratings. I left Size empty for "Varies with device" apps for the same kind of reason.

**Checking.** I checked that ratings were between 1 and 5, nothing was negative and all free apps had a price of 0. I also noticed some apps appear more than once with different review counts, so for questions like top installed or most reviewed apps I kept just one row per app. Otherwise the same app showed up twice in the top 10.

**Analysis and charts.** Then I went through all 25 questions using groupby, correlation, crosstab, binning and boxplots like the hints said. For the reviews I used TextBlob to get sentiment and then looked for common words to group complaints and praise into themes. All the charts are saved in the images folder.

## Key Insights

Most apps on the store are free (92.6%), and free apps get around 37 times more reviews than paid ones.

Ratings are pretty high overall. The average is 4.19 and 78.1% of rated apps have 4.0 or more.

About 81% of apps are rated Everyone.

Game, Communication and Tools have the most installs. The top 5 categories together make up 59.2% of all installs.

I was surprised that installs and rating are barely related (correlation of just 0.051). Ratings do go up a little with installs though, from 4.03 for apps with 1K to 10K installs up to 4.38 for apps with 10M to 100M installs.

There are 271 apps with a perfect 5.0 rating, but most of them are small apps with very few reviews (median of 68.5 reviews and 1,000 installs), so I wouldn't trust those ratings too much.

Price doesn't change ratings much for most paid apps (around 4.25), but apps above 50 dollars drop to 3.91.

Bigger apps get a bit more installs, but the link is not very strong (0.334).

In the reviews, high rated apps get 70.5% positive reviews and people often mention they are easy to use. For low rated apps the main complaints are bugs and crashes (19.1%) and problems after updates (14.9%).

## Recommendations

For the company:

1. Make free apps in popular categories like Game, Communication and Tools, and earn through ads or in app purchases.
2. Keep apps simple and easy to use since that's what users praise the most.
3. Test updates properly before releasing them. Bugs and bad updates are the biggest reasons for bad reviews.
4. Keep updating the app. 63.3% of apps were updated in the last 6 months, so users expect apps to stay active.
5. Don't price paid apps too high.

What could make this analysis better:

1. The data only has the last update date, so I could only check update frequency for 42 apps. Full update history would help a lot.
2. Installs are given as ranges like "1,000,000+" instead of exact numbers.
3. The data is from 2018, so it would be interesting to see if things have changed with newer data.
4. Reviews are only there for around 1,000 apps, which is quite limited.

Later I would also like to try building a simple model to predict an app's rating.

## Files

README.md, the notebook with all the code and answers, the two CSV files and the images folder with the charts.

## How to Run

Open the notebook on Kaggle, add the Google Play Store dataset and run all cells. If TextBlob isn't installed, run pip install textblob first. The charts get saved in an images folder.
