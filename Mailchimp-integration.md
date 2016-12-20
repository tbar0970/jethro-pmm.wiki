This is a quick intro of how to integrate Jethro with Mailchimp.

# How it works
Jethro can synchronize a mailchimp list with a Jethro saved report (see Persons > Reports).
This is achieved by a PHP script which you run regularly (eg nightly) using cron on your server.
(If you're an EasyJethro customer, EasyJethro support will set it up for you).
This script will add persons from Jethro to the mailchimp list.
Anyone in the mailchimp list who is not (any more) part of the Jethro report will be deleted from it.
If people receive an email and click "unsubscribe", mailchimp will mark them as unsubscribed and not send them any more emails.  They'll stay on the list.  
Unsubscribes are not sent back to Jethro.

# What you need
1. A Jethro system
2. A saved report in your jethro system which returns the people you want synced to mailchimp
3. A mailchimp account (they're free)

# Setup process
1. Save a report in Jethro and note its **Report ID** (eg 3).
1.  Generate an **API key** in mailchimp [https://us12.admin.mailchimp.com/account/api/](https://us12.admin.mailchimp.com/account/api/) eg 0dc19c9bb57d21294e5b23713588d641-us12
2.  Create a new list in mailchimp [https://us12.admin.mailchimp.com/lists/](https://us12.admin.mailchimp.com/lists/)  (You can use an existing list, but beware that any subscribers not found in the Jethro report will be deleted)
3.  Add four merge vars to the list, each of type text (Edit list > Settings > List fields and merge tags)
4.  Set each var's "Field Label" AND "merge tag" to the following:
    * CONG
    * AGEBRACKET
    * GENDER
    * STATUS
4.  UN-TICK the "visible" checkbox for each of these vars.
4.  Get the mailchimp **list ID** (Edit list > Settings > list name and defaults) eg 060741da80
5.  Run the mailchimp script directly at first:
```php /path/to/jethro/scripts/mailchimp_sync.php <ReportID> <APIKey> <ListID>```
6.  Inspect the mailchimp list - you should see the new subscribers added.
7.  Configure Cron on your server to run the  script regularly (consult your server hosting provider if you need help with this).