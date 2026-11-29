# ISM2411 Lab 13 — First DataFrame — Retail Sales Explorer, Ethan Kelby, VS Code
#1. What does a boolean filter do?

#A boolean filter is used to show only the rows that meet a certain condition. It checks each #row and returns either True or False. Rows that are true are kept, and rows that are false #are filtered out.

#2. What is the difference between df["revenue"] and df[["revenue"]]?

#df["revenue"] returns a Series, which is a single column of data. df[["revenue"]] returns a #DataFrame, which keeps the table format even though it only has one column. This difference #becomes important when using functions that require a DataFrame instead of a Series.

#3. Why would you choose pandas instead of Excel for this task?

#I would choose pandas because it makes it easier to work with larger datasets and repeat the #same analysis multiple times. Instead of doing everything manually, I can write the code once #and run it whenever I need to update the results. This makes the process faster and more #consistent.
