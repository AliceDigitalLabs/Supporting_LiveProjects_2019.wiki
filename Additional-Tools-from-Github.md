# Additional Tools you can build from source
**Make sure you do this first:** all of the applications here require npm (the Node Package Manager), and Python.
Make sure you have both of them installed and available from the command line. This is just a precaution; the CMDT machines should all have these tools installed. If not, try another lab location in the faculty.
**How to check:**

Use the command prompt. Type the following commands and check that you get the following responses: 
```
H:\>npm -v
5.6.0
```

```
H:\>python --version
Python 3.6.2
```

```
H:\>pip --version
pip 18.1 from c:\python36\lib\site-packages\pip (python 3.6)
```


## Evolus Pencil

**STOP PRESS** please note: Please make sure you install version [3.0.4](https://github.com/evolus/pencil/releases/tag/v3.0.4):  
Good News! Evolus Pencil is being actively developed! Bad news! Their current release (3.1.0) does not allow the installation of the export tool we use [Evolus Pencil Pretotype Plugin](https://rudylattae.github.io/evoluspencil-pretotype-template/). Use [3.0.4](https://github.com/evolus/pencil/releases/tag/v3.0.4).

Evolus Pencil is a prototyping and wireframing tool, which is ridiculously easy to use, and which exports your wireframes to html - so you can show them off, on GitHub Pages. It's simpler to master than AxureRP, and gives you results in half the time. 
### Building Evolus Pencil from source

1. ~Using GitHub desktop, clone the [Pencil repo](https://github.com/evolus/pencil) to your H:\ drive.~
1. Download the source code from [3.0.4](https://github.com/evolus/pencil/releases/tag/v3.0.4) to your H:\ drive.
1. In a cmd.exe (Command Prompt) window, go to the directory you cloned to.
1. Type the command `npm install`. This will cause the Node Package Manager to download all the project dependencies listed in its `package.json` file.
1. This should complete without errors (some warnings are OK)
1. Type the command `npm start`.
1. Evolus Pencil should start, just as if you had installed it.

### Installing Stencils for Android Lollipop
Make sure you install the Lollipop Stencils (a set of UI components you can use in your mock-up)  from [here](https://github.com/nathanielw/Android-Lollipop-Pencil-Stencils).

1. Download the stencils
1. Start Pencil
1. Go to Tools > Manage Collections.
1. Click on 'Install from File ...' 
1. Nominate the downloaded stencil file.
1. That's it! Your stencils are available in the 'Android Lollipop' collection.

### Exporting as a webpage
Once you've installed Pencil, don't forget to add the [Evolus Pencil Pretotype Plugin](https://rudylattae.github.io/evoluspencil-pretotype-template/). 
It will allow you to export really fine html, which you can publish onto GitHub pages. 

#### Full instructions for use:

**Your mockup must have one page called "Start"! If you do not do this, the template will not know which of your pages to show first.**  

1. Install the template through the Pencil > Tools > Manage Export Template menu
1. Export your mockup with the template by using the Document > Export Document... wizard.
1. Choose to export a Single web page for the Output format
1. Select All pages in the document for pages to export
1. Select the Pretotype Template as your export template, provide a destination and click Done

## OmniDB
[OmniDB](https://omnidb.org/en/) is a full featured Postgres database tool, which can be used from the browser. You can use this tool to connect to an empty database, and build it completely from scratch, using a nice GUI, rather than PSQL. Once done, you can export the whole thing or just its schema. Point is; it gets you moving quickly, getting your database up and running. It works on both local databases, and those accessible via a Postgres connection URL (Hosted, Heroku, AWS)

1. Using GitHub desktop, clone the [OmniDB repo](https://github.com/OmniDB/OmniDB) to your H:\ drive. (Make sure that it is the 2.12.0 version. Check [here](https://github.com/OmniDB/OmniDB/releases) for releases)
1. In a cmd.exe (Command Prompt) window, go to the directory you cloned to.
1. Type the command `pip install -r requirements.txt`
1. This uses the Python package manager, Pip, to install all the dependencies found in requirements.txt
1. Once done, `cd OmniDB`
1. Then, `python omnidb-server.py`
1. A Django server should start running from the command prompt:

```
Starting OmniDB websocket...
Checking port availability...
Starting websocket server at port 25482.
Starting OmniDB server...
Checking port availability...
Starting server OmniDB 2.12.0 at 127.0.0.1:8000.
Starting migration of user database from version 0.0.0 to version 2.12.0...
OmniDB successfully migrated user database from version 0.0.0 to version 2.12.0
Open OmniDB in your favorite browser
```

**DON'T FORGET!!** the server is running at  
```
localhost:8000
```  
You will need to login to the OmniDB service. Use the following default credentials:

```
username: admin
password: admin
```

That's it!




 






