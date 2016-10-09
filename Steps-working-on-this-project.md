# Create a ne wproject in symfony3
Downloading Symfony...

    5.15 MB/5.15 MB ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓  100%

 Preparing project...

 ✕  Symfony 3.1.5 was successfully installed but your system doesn't meet its
     technical requirements! Fix the following issues before executing
     your Symfony application:

 * simplexml_import_dom() must be available
   > Install and enable the SimpleXML extension.

 After fixing these issues, re-check Symfony requirements executing this command:

   php blog/bin/symfony_requirements

 Then, you can:

    * Change your current directory to /home/llll/projects/symfony3/blog

    * Configure your application in app/config/parameters.yml file.

    * Run your application:
        1. Execute the php bin/console server:run command.
        2. Browse to the http://localhost:8000 URL.

    * Read the documentation at http://symfony.com/doc

## Solution
Thanks guys, it turns out that it was indeed the php-xml package, so the following solved the problem:

### sudo apt-get install php-xml

# Install sqlite in php7
up vote
4
down vote
For PHP7, use

sudo apt-get install php7.0-sqlite3
and restart Apache