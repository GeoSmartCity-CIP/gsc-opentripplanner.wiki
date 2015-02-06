# Scripting

## Introduction

The aim of OTP scripting is to be able to use and automate OTP from within scripts.

The available languages right now are *Jython* and *Groovy*; Jython being the most tested and supported. All the examples in this page are using Python. OTP Scripting could easily support every language that supports BSF (Bean Scripting Framework), such as _Javascript_ of _Ruby_.

Jython is a Python-flavor using a Java JVM as runtime. Both languages are mostly compatible.

## Usage

There is currently 3 different modes for using scripting:
* Launching OTP with the `--script` command-line parameter, providing the script filename as an option.
* Starting an OTP server with the `--enableScriptingWebService` command-line parameter, and posting a script to execute to the `/ws/scripting/run` API end-point.
* Launching a Jython script with `otp.jar` in the classpath and creating the scripting entry-point bean in the script itself.

### Launching a script from OTP

Start OTP as usual with the `--script` option:

    java -jar otp.jar --graphs . --script myscript.py

This will start OTP with a default graph in the current directory and start the script `myscript.py`.

The return value of the script is discarded and printed to the log as a warning if the return value is not `null`.

### Scripting web-service

Start an OTP server as usual, adding the `--enableScriptingWebService` option:

    java -jar otp.jar --graph . --server --enableScriptingWebService

The API end-point `/ws/scripting/run` now accept script content to be run, posted as multi-part form data.

To post a script to run, you can use either:
* The online form at `http://host:8080/scripting.html`, where you can upload a localfile to the server;
* Using `curl` from the command-line, such as:

    curl --form "scriptfile=@myscript.py" localhost:8080/opt/scripting/run

The return value of the script is passed as the return value of the web-service, in textual form. This can be used to return some value to the client (for example data in CSV form).

The standard output / error streams of the script (the place where the various `print` statements are printed)
is the standard output of the OTP server (the console where you start the OTP server).

The default location where files are loaded or saved is the working directory of the server, usually the directory from where you started the OTP server.

*Warning*: Enable this web-service on public-facing server is rather dangerous as this will open a whole range of exploit on the application.

### Using OTP as a library

You can easily use the OTP scripting API directly from within a script.

For example in python, you simply have to write:

    #!/usr/bin/jython
    from org.opentripplanner.scripting.api import OtpsEntryPoint
    otp = OtpsEntryPoint.fromArgs([ "--graphs", "." ])
    # ... the rest of your script goes here ...

*Note*: Due a guava bug, there is an incompatibility between Jython 2.3 / 2.5 and OTP. To solve this bug, you can launch your jython script using the following (Jython 2.5.2 on Debian Wheezy):

    java -cp otp.jar:/usr/share/java/jython.jar:/usr/share/jython/Lib/ org.python/util.jython myscript.py

Replacing `/usr/share...` directories by the appropriate location.

## Script tutorial

TODO

## API

For a complete documentation, please see the [online JavaDoc](http://docs.opentripplanner.org/javadoc/master/) of all classes within the `org.opentripplanner.scripting.api` package.

Classes in this package are meant to be kept stable in time, at least regarding backward compatibility.

## Merging OSM data

It is sometimes necessary, in order to compare various street options, to modify OSM data. If they do not correspond to existing reality (for example a planned new road or change in one-way traffic direction), those modification can't be applied to the master OSM database. A solution to this is to edit the OSM data locally with an editor such as JOSM. The problem is that those editors can't edit too large areas such as a whole city or region, so you can edit only a small region at a time.

### Solution 1 - merging OSM files using `osmosis`

The following procedure address this issue:

1. Extract the area you want to modify using the `osmosis` tool, or download it directly in the editor (JOSM).
2. Edit your planned modification (adding new elements, changing the tags of existing elements, or disabling elements you want to remove). *Make sure you DO NOT upload your modifications to the master OSM repository!*
3. Save the modified region as OSM XML format (`modif.osm`)
4. Convert the modified region to OSM PBF (binary) format, using [`osmconvert`](http://wiki.openstreetmap.org/wiki/Osmconvert):

    osmconvert modif.osm --out-pbf  > modif.pbf

5. Merge the modified zone with the original whole zone (`zone.pbf`) using `osmosis`:

    osmosis --read-pbf file=zone.pbf --read-pbf file=modif.pbf --merge --write-pbf omitmetadata=true file=zone-modif.pbf

6. Build your graph using the resulting `zone-modif.pbf`.

### Solution 2 - Reading original and modified.

TODO Currently OTP has not the capability of ordering OSM files to read, so this is not an advised method.

Follow the same steps as solution 1 up to step 3, then build the graph using the two files (original whole zone and modified restricted zones) in the following order:

1. First the modified restricted zones,
2. Second the whole original zone.

### How to remove elements

Do not remove roads or tags if you want to remove an element, as during the merge the removed elements will be re-applied again from the original un-modified data. You can however workaround this by disabling an element or a tag by providing a _no-op_ tag. For example to remove a road you can set it's `highway` tag to `proposed` or `abandoned`.