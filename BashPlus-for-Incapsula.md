# This page is still under construction

Getting started

You start by sourcing bash+ functions

![](https://github.com/monstruooo/images/raw/master/dnsme/src_func.jpg)

Once you have the functions in your shell and you run the command incap for the first time, you will be prompted for credentials. These are saved as variables inside your shell until you leave the current session

![](https://github.com/monstruooo/images/blob/master/incap/incap_cfg.png)

Finally, you download your Incapsula configuration by running command `incap updatedb`

![](https://github.com/monstruooo/images/blob/master/incap/incap_updatedb.png)

`incap updatedb` will be explained in more detail later in one of the next sections 

Once the Incapsula configuration downloaded, you can list all your sites by running `incap ls sites`

![](https://github.com/monstruooo/images/blob/master/incap/ls_sites.png)

You can filter the list using `grep`. 

![](https://github.com/monstruooo/images/blob/master/incap/ls_sites-grep_oskar.png)

There is no site whose name or origin includes oskar at this point.

Next, lets create a new Incapsula site using command incap site mk 

![](https://github.com/monstruooo/images/blob/master/incap/site_mk.png)

This time when we filter incap ls sites with grep, the new site shows up



Introduction into bash+ for Incapsula by example

This is a real world case of the Incapsula extension of bash+ in action. 

The request came to disable TCP-pre-pooling on all sites under a certain Incapsula account (Incapsula account is a group of sites). 

So you go to Incapsula online [API Doc Manual](https://my.incapsula.com/api/docs/v1/sites) and find relevant instructions

![](https://github.com/monstruooo/images/blob/master/incap/api_guide.png)

Basically, to disable pre pooling you need to send a POST request to https://my.incapsula.com/api/prov/v1/sites/performance/advanced 

Your request should look like this:
api_id=<Your API id>&api_key=<Your API key>&site_id=<Your site id>&param=tcp_pre_pooling&value=false

To run such a request you use command incap api. The command simplifies your task. You only need to copy relevant arguments from the API Manual. Your command would look like this:

incap api  “site_id=<Your site id>&param=tcp_pre_pooling&value=false”  /api/prov/v1/sites/performance/advanced

The only parameter missing with this command is the site id. In the next page you will find the ids of all sites of that account

You can list your sites and their configuration using command incap ls. For this example,  you run incap ls accounts to receive the list of your accounts

![](https://github.com/monstruooo/images/blob/master/incap/ls_accounts.png)

Next, you run incap ls accounts <account id> and receive the list of all sites under that account

![](https://github.com/monstruooo/images/blob/master/incap/ls_accounts_account.png)

To save all site ids into the variable , you run:
ids=$( incap ls accounts <account id> | egrep -o ^[0-9]+)

And finally you run the entire command as:

```
for id in $ids ; do 
    incap api  “site_id=${id}&param=tcp_pre_pooling&value=false”  /api/prov/v1/sites/performance/advanced
done
```

Listing Incapsula sites,accounts and configuration 

At the top level bash+ for Incapsula displays 4 pseudo directories: accounts, sites, origins and cache

![](https://github.com/monstruooo/images/blob/master/incap/incap_ls.png)


You have already seen how to work with sites and accounts by now. 
One additional command is incap ls sites <site id> prints a summary of the site configuration

![](https://github.com/monstruooo/images/blob/master/incap/ls_sites_site.png)

Origins work on the same principle as accounts. There is a list of all origins your sites point to. 

![](https://github.com/monstruooo/images/blob/master/incap/ls_origins.png)

You can also print all sites that point to a certain IP or hostname. 
This is useful when you need to get the ids of all sites that should be migrated from one data center to another

`incap ls origins <origin>`

![](https://github.com/monstruooo/images/blob/master/incap/ls_origins_origin.png)

`incap ls origins` is not only easier to work with. incap ls sites/accounts truncates long hostnames to keep the output in a table. incap ls origins <origin ip/hostname> will output exactly the sites you need with no place for errors

Printing original configuration json with incap cat 

You can print the original json of Incapsula configuration using incap cat command
incap cat accounts will print the json of all your accounts

![](https://github.com/monstruooo/images/blob/master/incap/cat_accounts.png)

incap cat sites will print jsons of all files. Not showing here

incap cat sites <site id> or <site name> will print the json of that site

![](https://github.com/monstruooo/images/blob/master/incap/cat_sites_site.png)


incap cat sites <site id/domain> print configuration stored locally. If you want to be 100% sure that you are not missing any changes, for example done by other people thru Incapsula web site, use incap site status <site id>. This command will download the latest configuration of the site from Incapsula API

Notes on incap updatedb
