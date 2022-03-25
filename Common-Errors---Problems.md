## On startup I get an error about:
<a name="provider_searches"></a>
```sqlite3.IntegrityError: UNIQUE constraint failed: provider_searches.provider```

There are 2 ways to fix this as it is due to a corrupted table of previous entries that were not being handled correctly. 

If you start Mylar using a [command line](#cli), or if you cannot set it via the command line an [ini option](#config) is available (ie. docker users):

<a name="cli"></a>
### Command line Usage
> If you start mylar via command line, add the ``maintenance -cp`` switches (they have to be issued last in the startup command). 

> _An example startup command would be something like ``python Mylar.py -v maintenance -cp`` to enable verbose logging, while using the clearproviders switch._

<a name="config"></a>
### Config.ini Setting
> With Mylar not running, open your config.ini in your favourite editor and find the ``clear_provider_table`` in the _[General]_ section of the ini, and set it to ``True``. 

> If it doesn't exist, either start Mylar and shut it down so it can create it, or just add it to the _[General]_ section of the config.ini manually (``clear_provider_table = True``) and then start up Mylar.

When it starts in either situation, it will perform the following in sequence:
- identify being in maintenance mode
- remove the provider_searches table and then recreate a blank table
- change the ini value to False if it was set
- restart Mylar using your normal settings so you can keep on truckin'