## pyalienlife
### Farms (remote: `pyfarms`)
* `register(farm_name, kingdom_name)` - register a farm type for module restrictions
  * `farm_name` - [string] name of the farm building without the `-mxXX` suffix
  * `kingdom_name` - [string] determines the icon used for the disabled farm overlay, one of: 'animal', 'plant', 'fungi'

* `unregister(farm_name)` - unregister a farm type for module restrictions
  * `farm_name` - [string] name of the farm building without the `-mxXX` suffix

## pycoalprocessing
### PyWiki (remote: `pywiki`)
* `add_page(args)`
* `add_section(name)`
* `open_page(player, index)`
* `get_wiki_gui(player)`
* `get_pages(player)`
* `get_pages_contents(player)`
* `get_page_title(player)`
* `get_page_searchbar(player)`