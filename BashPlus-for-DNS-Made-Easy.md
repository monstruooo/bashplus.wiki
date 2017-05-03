Bash+ achieves its goal by:
- Taking care of such tasks as managing authentication/authorization tokens and limit rates
- Downloading and caching, when necessary, sites/accounts information
- Providing built-in commands for most basic/common tasks
- Providing tools that allow users to easily construct custom API requests by just copy-pasting relevant instructions from API manuals and without having to know the intricacies of accessing the given API

Bash+ can be seen as a revival of the original Unix/Linux philosophy of “Keep it simple - Keep it in a pipe”. That is, complex tasks should be carried out by a bunch of small simple commands organized in a pipe because there is beauty in simplicity.

Contrary to the common misconception, integrating APIs into the Linux shell is very easy. And bash+ already provides enough examples, conventions and common functions to make such an effort a breath. If every one of you writes a bash+ extension for an API you work with, the end result of our collective effort will be a super-shell that can do everything.

***

### 1. Getting started
### 2. Listing/Creating records

***

### **Getting started**

You start by sourcing bash+ functions

![](https://github.com/monstruooo/images/blob/master/dnsme/src_func.jpg)

When you first run any command, you are prompted for your API keys. Your keys are then saved as variables inside your shell and will persist until your close the current shell session

![](https://github.com/monstruooo/images/blob/master/dnsme/dnsme_cfg.jpg)

If you want to enter your credentials again, run command _dyn cfg reset_

Next you list your domains and create a new domain

![](https://github.com/monstruooo/images/blob/master/dnsme/mk_domain.jpg)

As you could notice the new domain has become visible only after command _dyn updatedb_
This is because bash+ works from local cache. When you list your domains for the first time, bash+ detects that there is no cache and downloads the list of domains from the API. However, once the cache is filled, _dnsme ls_ doesn't attempt to contact the API again and continues to use the cache until you issue command _dnsme updatedb_

***

### **Listing/Creating records**

Next we create two A records, one of them naked. Notice that until _dnsme updatedb <domain>_ is run, new records are not listed. This is because _dnsme ls_ uses local cache

![](https://github.com/monstruooo/images/blob/master/dnsme/mk_A_records.jpg)

Next we are adding a TXT and a CNAME. 
Notice again the use of _dnsme updatedb_ to refresh the domain data
Also, notice how you can configure a different TTL than default 1800

![](https://github.com/monstruooo/images/blob/master/dnsme/mk_TXT_CNAME.jpg)

If you want to create records of other types, consult the [API documentation](http://www.dnsmadeeasy.com/pdf/API-Docv2.pdf)

For example, for an MX record you will need additional mxLevel field

![](https://github.com/monstruooo/images/blob/master/dnsme/record_fields.jpg)

So you will add mxLevel= to the list of arguments of _dnsme mk_

![](https://github.com/monstruooo/images/blob/master/dnsme/mk_MX.jpg)

***

### **Updating records**

You update records the same way you create them with the exception of naked records. 
For normal records just run _dnsme mk_ again with parameters you need

![](https://github.com/monstruooo/images/blob/master/dnsme/update_record.jpg)

For naked records, you need to specify their id to identify them

![](https://github.com/monstruooo/images/blob/master/dnsme/update_naked.jpg) 

You can add id when working with any existing record, not only naked. This may even make the command run a bit faster

***

### **Deleting domains and records**