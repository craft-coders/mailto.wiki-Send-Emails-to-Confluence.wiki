Welcome to the "mailto.wiki - Send Emails to Confluence" user documentation.

This add-on converts emails to Confluence pages or blog posts. You can store and reference newsletters, your meeting notes or documentation in Confluence Cloud.

## How it works

After the installation you can registrer up to 10 email addresses on our mail servers ending in @mailto.wiki. Then you can send emails to these addresses and they will get posted to Confluence. You can also use the email addresses to subscribe to newsletters and use them everywhere else where you can use email.

![](https://github.com/craft-coders/mailto.wiki-Send-Emails-to-Confluence/raw/master/Flow.png)

## First Steps

### Installtion

This add-on is available on the Atlassian Marketplace and can be installed
as usual through the universial plugin manager.

See: https://confluence.atlassian.com/conf610/managing-add-ons-or-plugins-952622971.html

### Post installation:

* Visit the add-on configuration page (https://[yourcompany].atlassian.net/wiki/plugins/servlet/ac/mailtowiki/email-to-confluence-configure).
* Registrer at least one email address.
* Choose a default space and content type (page or blog post).
* Save the configuration.

That's it you can now send emails to your new email address and they will get posted into you choosen default space and content type.

## Advanced Configuration

The configuration page offers several advanced settings in tabs:

### 1. Space Rules

Here you can setup advanced rules for determining in which Confluence spaces emails will land and if they should be posted as blog posts
or pages.

### 2. Email Suffixes

To fight SPAM you can limit email traffic comming from emailaddresses ending in certain suffixes. Like @yourcompany.tld.

### 3. Formatting

In this tab you can decide how images, html-tables, html formatiton etc. are treated when converting the contents of emails to confluence posts. You can also choose if you prefer html or plain text mails.

### 4. Attachments

# Feature Overview
* **Sending Emails to Confluence**
* **Space-Rules** allows you to have fine-grained cStoreontrol over which content belongs to which space.
* **Formatting** To keep things consistent across all your pages and blog-posts, you can decide how we should format a new page or blog-post that is created based on an incoming email.
* **Adding Attachments**: You can add email attachments that will be uploaded to your page/blog-post
* **Sender-Whitelist**: Define sender-suffixes (e.g. *@my-company.com) that are allowed to send emails to your @mailto.wiki addresses. All other senders will be blocked.
* **Content-Type evaluation**: Specify whether you want email attachments added to your page/blog-post in general and if so which Content-Types should be allowed
* **Spam filtering**: Our Email server is running anti-spam services to prevent spam-content from being posted to Confluence.
* **Virus screening**: Our Email server is running virus screening services to prevent malicious attachments from being posted to Confluence.
* **Data ownership**: Sensitive data is stored within your Confluence instance and not on our servers.
* **Data encryption**: Data sent between Confluence and our services is fully encrypted using state-of-the-art technology.

# Further Information
* Technical Documentation
* FAQ
* Privacy Policy
* EULA



