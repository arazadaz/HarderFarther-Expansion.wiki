Outposts are a simple addition to Harder Farther that allows you to define extra points of origin when calculating the difficulty. By default, only the spawn is used, so difficulty is calculated from spawn out. However, you can define other points of origin within the config file by appending the outposts list.

New outpost can be defined as such in the relevant field in the primary config:

"x.y,x.y"

The coordinates themselves must be separated with a period, and the pairs separated with a comma.

If you don't want spawn to be considered an outposts, you can turn it off in the config, but unless there's another specified outpost, you will run into errors.