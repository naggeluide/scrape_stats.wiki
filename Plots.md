So far the only plot function is in plot_stats_basic.py .

In ipython:

`execfile('plot_stats_basic.py')`

Examples (based on my own stats because I'm too lazy to make up fake data right now):

`xls_file = 'my_xls_file.xlsx`

`all_stats_plot_work(xls_file, 'your name upon my gravestone')`

[[https://github.com/naggeluide/scrape_stats/blob/master/gsex0.png|alt=gsex0]]

This is the very basic plot function, with all the defaults enabled.

`all_stats_plot_work(xls_file, 'your name upon my gravestone',subs=True,perhit=True)`

[[https://github.com/naggeluide/scrape_stats/blob/master/gsex1.png|alt=gsex1]]

Now plot the number of subscribers as well. Divide all stats by the number of hits.

all_stats_plot_work(xls_file, 'In Which Dabi is Definitely Not',subs=True,wc=True,kfac=20)

Remember that Excel sheet names cannot exceed 31 characters or include any of these special characters: : \ / ? * [ ]

To get around this, each special character is exchanged with a - in scrape_stats.py, and titles longer than 31 characters are shortened. So the sheet name may not always correspond to your work title!

[[https://github.com/naggeluide/scrape_stats/blob/master/dabiex.png|alt=dabiex]]

Options enabled here are: show number of subscriptions, show word count (automatically divided by 1000), change the factor by which hits are divided by for plotting from default 10 to 20. 
