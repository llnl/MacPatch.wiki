In order for clients to patch new version of a new macOS, additional software catalogs need to be added. On the master server. 
This is done by editing **"/opt/MacPatch/Server/etc/patchloader.json"** file. Simply add a new entry to the Catalogs array.

An entry is comprised of 3 attributes. They are osver(String), catalogurl(String), enabled(bool). The osver attribute is the Major and Minor versions of a os version string (e.g. 10.12).

Example Entry:
<pre>
{
     "osver": "10.12",
     "catalogurl":"/content/catalogs/others/index-10.12-10.11-10.10-10.9-mountainlion-lion-snowleopard-leopard.merged-1.sucatalog",
     "enabled": true
}
</pre>

### Catalog URLS
* 10.9
    - /content/catalogs/others/index-10.9-mountainlion-lion-snowleopard-leopard.merged-1.sucatalog
* 10.10
    - /content/catalogs/others/index-10.9-mountainlion-lion-snowleopard-leopard.merged-1.sucatalog
* 10.11
    - /content/catalogs/others/index-10.11-10.10-10.9-mountainlion-lion-snowleopard-leopard.merged-1.sucatalog
* 10.12
    - /content/catalogs/others/index-10.12-10.11-10.10-10.9-mountainlion-lion-snowleopard-leopard.merged-1.sucatalog
* 10.13
    - /content/catalogs/others/index-10.13-10.12-10.11-10.10-10.9-mountainlion-lion-snowleopard-leopard.merged-1.sucatalog