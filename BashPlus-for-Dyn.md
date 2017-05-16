Summary:
- [Activating the Bash+ DynDNS extension](#getting-started-with-bash)
- [Listing/Searching/Creating domains](#listingsearchingcreating-domains)
- [Creating records](#creating-records)
- [Updating existing records](#updating-existing-records)
- [Listing/filtering domain records](#listingfiltering-domain-records)
- [Deleting domains/records](#deleting-domainsrecords)
- [Custom API requests](#custom-api-requests)
- [Appendix A. Notes for scripters](#appendix-a-notes-for-scripters)

***

### **Getting started with bash+**

You start by sourcing the file `common.functions`. This will source all other files that contain bash+ functions

![](https://github.com/monstruooo/images/blob/master/source_functions.jpg)

Once you have the functions in your shell and you run the first DynDNS command (any command), you will be prompted for credentials. These are saved as variables inside your shell until you leave the current session

![](https://github.com/monstruooo/images/blob/master/dyn.com/cfg.png)

***

### **Listing/Searching/Creating domains**

You can list all domains in your account with the command `dyn ls`

![](https://github.com/monstruooo/images/blob/master/dyn.com/dyn_ls.png)

Now lets create a new domain. Notice the use of `grep` to filter domains. All standard bash tools are available to you in bash+

![](https://github.com/monstruooo/images/blob/master/dyn.com/mk_domain.png)

***

### **Creating records**

Next, we populate the newly created domain with some records.

Creating a naked A record

![](https://github.com/monstruooo/images/blob/master/dyn.com/record_mk_A.png)

Creating a cname 

![](https://github.com/monstruooo/images/blob/master/dyn.com/record_mk_cname.png)

Created a naked text record and listing that record by its id to see all its values

![](https://github.com/monstruooo/images/blob/master/dyn.com/record_mk_txt.png)

***

### **Updating existing records**

You can also update existing records, using the same command `dyn record mk`

![](https://github.com/monstruooo/images/blob/master/dyn.com/record_has_name_update.png)

Updating naked records is more tricky. You should incorporate the record id in your command.
You do it using a special `<id>/@` notation 

![](https://github.com/monstruooo/images/blob/master/dyn.com/record_naked_update.png)

You can use `<record id>/<record name>` notation to update normal records too. This would make your commands run faster when updating existing records

***

### **Listing/filtering domain records**

You have four ways to list records:
- `dyn ls <domain>` lists records but without values. Fast
- `dyn ls <domain> all` lists all records with their values. Takes time.
- `dyn ls <domain> naked` lists all naked records with values
- `dyn ls <domain> id1 id2 id3`

![](https://github.com/monstruooo/images/blob/master/dyn.com/dyn_ls_4_ways.png)

***

### **Deleting domains/records**

To delete records, run `dyn rm <domain> <record1 id> <record2 id> ...`
Multiple records can be specified at the same time

![](https://github.com/monstruooo/images/blob/master/dyn.com/rm_records.png)

To delete domain, run `dyn domain rm <domain>`. For example `dyn domain rm oskar-test.com`

This command asks for confirmation. In case you are running it in a script, use regular bash redirection to simulate user input

![](https://github.com/monstruooo/images/blob/master/dyn.com/rm_domain.png)

***

### **Custom API requests**

The command `dyn record mk` above can process records of the type A, CNAME and TXT. It doesn’t work with MX or SRV records. However, you can take advantage of bash+ functions to easily create your own requests to the API. 

Bash+ has function `dyn_api` to access API that can be also evoked as `dyn api`

![](https://github.com/monstruooo/images/blob/master/dyn.com/dyn_api_func.png)

`dyn_api`  takes care of some aspects such as initiating and maintaining the authorization token. 
You only need to complete your request with relevant arguments to curl 

So lets take as an example creating an MX record.
From the online API manual:

![](https://github.com/monstruooo/images/blob/master/dyn.com/api_syntax.png)

HTTP Action POST means that your request should include `-X POST` switch   
```
dyn api -X POST 
```
You provide arguments with switch `--data`
```
dyn api -X POST --data <arguments>
```
API expects arguments in the json format. You can use bash+ `args2json` function to easily construct the json

For your MX record,  `args2json` would look like this:
```
args2json rdata.preference=0 rdata.exchange=mail.oskar-test.com ttl=14400
```
And this is the json for API you receive from args2json: 
```
{"rdata":{"preference":0,"exchange":"mail.oskar-test.com"},"ttl":14400}
```
In the screenshot below I first save the output of `args2json` to a variable and then use this variable in my command.

The last parameter to `dyn_api` is the url you send your request to

In the screenshot below it all comes together as we create the MX record. 

![](https://github.com/monstruooo/images/blob/master/dyn.com/mk_record_MX.png)

Immediately after the record is created you run command `dyn publish changes <domain>`. Until you run this command, your configuration changes such as new/updated records are not applied

The format `<command1 > && <command2>` in bash means that command2 only runs if command1 finished successfully 

***

### **Appendix A. Notes for scripters**

Bash+ takes care of several aspects of accessing DynDNS:
- Token management
- Publishing changes

Basically whenever you use bash+ dyndns extensions, an authorization token is automatically requested and kept alive. Bash+ functions don’t delete the token after completing their requests. However, DynDNS considers it a good practice to close the token when the task is completed. In case you want to close the token, use `dyn token kill` command.

Sometimes you may want to run asynchronous requests to API with different tokens to avoid the rate limit (5 requests/second). In this case you would run your requests in subshells at the background. To cause bash+ to request a ticket for your subshell, localize variables `dyn_token` and `dyn_token_ts` after you start the subshell. New token will be then requested when you run `dyn api` inside the subshell. You can close the token with `dyn token kill` command at the end of the subshell.  Here is an example from one of the bash+ functions

![](https://github.com/monstruooo/images/blob/master/dyn.com/token_kill.png)

Another aspect to consider is the publishing of changes. Most API commands of DynDNS only submit their changes to the API without actually implementing them. You need to send a publish command to activate the new configuration. Keep in mind that if you delete the authorization token, all updates submitted using this token are lost. You need to publish your changes before you close the token

Bash+ has two commands dyn publish zone <domain> for newly created domains and dyn publish changes <domain> to publish new/updated records.

All commands that add/update domain/records that come with bash+ publish changes after every API request. In case you work with many records in the same domain, you may prefer to save on requests and  first submit all your changes using dyn_api command and only then publish them. 

The following error codes are returned by dyn api. You can use them to identify the source of error and also to know what kind of output is saved in res variable
- 0 - Request succeeded
- 1 - The API informed you that your request failed
- 2 - The request failed and the response is not in json format (DynDNS responds to certain errors with html pages)
- 10+ Curl failed and res contains the curl error message. All curl error codes are recalculated by adding 10 

Normally dyn api provides no output besides printing  error messages to stderr if the request failed. 

![](https://github.com/monstruooo/images/blob/master/dyn.com/dyn_api_errors.png)

Since dyn api doesn’t return output, you don’t pipe or save to variables the output of  your requests. If you have just run a request to API using dyn api command, its  output is stored in the variable res. Errors are also saved into this variable in case you want to see the complete response of a failed request

![](https://github.com/monstruooo/images/blob/master/dyn.com/echo_res.png)

If you want to  view or process the response from the API in a more friendly format, you can pipe the variable res thru  the function json2bash provided by bash+ 

![](https://github.com/monstruooo/images/blob/master/dyn.com/json2bash.png)

For your own functions, you can use dyn_msg command to print info/error messages
The convention in bash+ is to always  send messages to stderr by using 1>&2 redirection

![](https://github.com/monstruooo/images/blob/master/dyn.com/dyn_msg.png)