Running a Web Page on the Hortonworks HDP 2.2 Sandbox

The Hortonworks Sandbox is useful for develop your Hadoop workflows, from ETL to debugging Hive queries and Pig Scripts.  The sandbox can also be setup to run a web page. This makes it perfect to develop a quick and dirty UI for a POC or beginning development on a custom UI for your Hadoop ecosystem without setting up a cluster.

There are only 5 steps to get a web page running on the sandbox.

1. Create a directory in /var/www/html/ for the web page
2. Add “ProxyPass /my_directory !” in /etc/httpd/conf.d/hue.conf after the line “ProxyPass /cgi-bin !"
3. Add your website files to your directory under /var/www/html/
4. Run "service httpd restart"
5. In your browser, go to 127.0.0.1:42080/my_directory,  your index.html page should appear.

It is important to note that on the Hortonworks sandbox, port 80 is forwarded to 42080.  Because of this, the Ganglia and Nagios UI from Ambari will also not work until you add the port 42080 to the URL.  This is not due to any changes made in the prior steps, but would need to be done if running a fresh sandbox.  Also, if you want to run any PHP extensions, you will need to install them manually and restarting httpd. To determine what PHP extensions are running you can run “php -me” in the command line which will list the currently installed extensions.
Thats all that is needed to run a web page from the HDP 2.2 sandbox.

