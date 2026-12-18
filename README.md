# Playoff race tracker

Live tracker for our three-week playoff race (weeks 15-17), pulling scores from the public Sleeper API.

- Week 15: the lowest single-week score of the four playoff teams is cut.
- Week 16: the lowest two-week total of the remaining three is cut.
- Week 17: the higher three-week total wins.
- Ties at a cut go to the higher seed. Seeds are the top four by record.

It refreshes every minute while a week is in progress. Open `index.html` or the GitHub Pages site.
