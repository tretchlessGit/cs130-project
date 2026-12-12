## Data Source(s)

- I used data from the ‘Video Games’ collection on the CORGIS Dataset Project website:
  https://corgis-edu.github.io/corgis/csv/video_games/
- This data was compiled by Dr. Joe Cox and relates to video games published between 2004 and 2010.
- Originally, there were 1,212 rows of data across 36 columns.

## Data Preparation/Cleaning

- I loaded in the data (from a CSV) and split it up into lists.
- From these lists, I recognised the key columns to analyse – Title, Features.Online? and Metrics.Sales.
- I then checked for any rows where sales data was not provided, along with checking for rows with incorrect information (such as invalid information for Features.Online?) and for games with no review score. No problems were identified.
- I changed the data within the Metrics.Sales column to a float type to allow me to do analysis on this data.
- I identified 209 game titles which had more than one game release. I then merged together the sales data for each of these game titles, resulting in 908 distinct game titles.
- I recognized that 75 games had both online and offline versions.
- Using this information, I split games into three groups – online (298 games), offline (535 games) and mixed (75 games).
- For each of these groups, I worked out the sum and both the mean and median sales.
- I analyzed both the mean sales per game title and mean sales per game release to assess how the number of game releases impacted these statistics.
- For the mixed group, I further divided games into online and offline versions to analyze sales data.

## Assumptions

- I assumed that games with the same title corresponded to different versions of the same game.
- I assumed that sales data for different versions of the same game could be summed.
- According to information provided in the CORGIS data description, I assumed sales data was recorded in millions of dollars.
- If all versions of a game enabled online functionality, then I labelled this game as being an online game.
- Conversely, if none of a game's versions allowed online functionality, then I labelled this as an offline game.
- Games which had both online and offline versions were labelled as mixed.
- Sales data was used to assess how successful games were.

## Limitations

- Only games published between 2004 and 2010 are included in the dataset. Therefore, my analysis may not fully reflect the current gaming market..
- Additional variables (for example, which gaming consoles a game was available on, the game type, level of marketing and whether it is part of a well-known game series) may also have an impact on sales.
- Mixed games tended to have more game versions than either online or offline games, potentially accounting for why mixed games achieved higher average sales per title.
- Whilst online games tended to achieve higher sales than offline games, this does not automatically imply that online functionality was the cause of this increased sales performance. (Especially at the time).