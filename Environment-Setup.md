### Installing JDK (1.8+)

Rems is written with clojure which runs on the JVM. If you don't already have the required JDK 8 installed on your machine, openjdk can be downloaded from [here](http://www.azul.com/downloads/zulu/).
### Leiningen (v. 2.+)

Leiningen can be installed through your system's package manager provided that it doesn't contain an outdated version. With mac the installation process is easily done with [homebrew](http://brew.sh/):     

`brew install leiningen`

An alternative option is to issue the following commands:
```
sudo env LEIN_ROOT=true curl -L -o /usr/local/bin/lein https://raw.githubusercontent.com/technomancy/leiningen/2.6.1/bin/lein
sudo chmod u+x /usr/local/bin/lein
sudo chown <user_name> /usr/local/bin/lein
lein self-install
```
In case of problems more information is available at https://leiningen.org/.

### Lighttable IDE

[Lighttable](http://lighttable.com/) provides a good workflow for developing clojure. You can for example use it to connect to a repl, open a browser tab to view what are site currently looks like or evaluate code inline.
### Running the application

To start the server simply type:                    

`lein run`

By default the server will be started to port 3000. If you wish to change this, you can run the command by giving it an alternative port by passing it parameters:                    

`lein run -p 8080`

### Running tests

It is possible to run the test set once by running lein test in the command line. You can also run tests continuously whenever a change is detected in a namespace by running:                    

`lein test-refresh`

This makes testing new versions of dependencies and code changes a less anxious experience as you can see whether the tests pass immediately.
### REPL

REPL is an acronym that stands for read-eval-print loop. Basically this means that it is an interactive command line environment where clojure code can be executed. REPL is an essential part of clojure development since code can be tested, debugged etc. in this environment. To launch a repl issue the command:  

`lein repl`

When we run our application with lein run, a nRepl server will also be started by default to port 7000. We can connect to it by issuing the following command:  

`lein repl :connect localhost:7000`

We can now run our applications functions, but we must first load the namespace the functions are accociated to. Let's say we a have file in <project-name>/src/<application-name>/routes/home.clj that has a function called about-page that we want to call. First we will load the namespace:  
```
(load "<application-name>/routes/home")
(in-ns '<application-name>.routes.home)
```

Notice how we omit the filename extension and that the slash symbol is replaced by a dot in the in-ns function. Don't forget the ' symbol while calling in-ns. Now we can call about-page function.  

`(about-page)`