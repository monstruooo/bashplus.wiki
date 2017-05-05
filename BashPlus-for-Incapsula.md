# This page is still under construction

Getting started

You start by sourcing bash+ functions

![](https://github.com/monstruooo/images/raw/master/dnsme/src_func.jpg)

Once you have the functions in your shell and you run the command incap for the first time, you will be prompted for credentials. These are saved as variables inside your shell until you leave the current session

![](https://github.com/monstruooo/images/blob/master/incap/incap_cfg.png)

Finally, you download your Incapsula configuration by running command _incap updatedb_

![](https://github.com/monstruooo/images/blob/master/incap/incap_updatedb.png)

incap updateb will be explained in more detail later in one of the next sections 

Once the Incapsula configuration downloaded, you can list all your sites by running incap ls sites

![](https://github.com/monstruooo/images/blob/master/incap/ls_sites.png)

You can filter the list using grep. 

![](https://github.com/monstruooo/images/blob/master/incap/ls_sites-grep_oskar.png)

There is no site whose name or origin includes oskar at this point.

Next, lets create a new Incapsula site using command incap site mk 

![](https://github.com/monstruooo/images/blob/master/incap/site_mk.png)
