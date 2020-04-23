# LocaliZoom-nonlinear

URL: https://www.nesys.uio.no/NonLinTest/

## Basic startup

This method is expected to bring up a single series, and as it involves logging in into Navigator, series can be private too

 1. open https://www.nesys.uio.no/NonLinTest/
 2. provide N3 credentials
 3. copy a LocaliZoom link from N3 (simply start LocaliZoom from N3), such as http://cmbn-navigator.uio.no/navigator/filmstripzoom/filmstripzoom.html?atlas=200000&series=5946&preview=WHSRatv2Preview.png

An intermediate page (https://www.nesys.uio.no/NonLinTest/login.php) is expected to inform you if login is successful ("You are successfully logged in. Continue") or failed ("You are not logged in."), and in case of success clicking "Continue" opens the actual viewer link, something like https://www.nesys.uio.no/NonLinTest/filmstripzoom.html?atlas=200000&series=5946&preview=WHSRatv2Preview.png

### Working with multiple blocks

Having the viewer properly access Navigator, the `series` part of the link can be extended with multiple block identifiers, separated by comma:

 * Link with single block, 5946: [https://www.nesys.uio.no/NonLinTest/filmstripzoom.html?atlas=200000&**`series=5946`**&preview=WHSRatv2Preview.png](https://www.nesys.uio.no/NonLinTest/filmstripzoom.html?atlas=200000&series=5946&preview=WHSRatv2Preview.png)
 * Link with block 5947 added: [https://www.nesys.uio.no/NonLinTest/filmstripzoom.html?atlas=200000&**`series=5946,5947`**&preview=WHSRatv2Preview.png](https://www.nesys.uio.no/NonLinTest/filmstripzoom.html?atlas=200000&series=5946,5947&preview=WHSRatv2Preview.png)

# Advanced startup

All the links above work without actually logging into Navigator as the series/blocks appear in the examples are public ones. Just as LocaliZoom links in N3, LocaliZoom-nonlinear links with public datasets can be shared with users having no access to N3.

Constructing LocaliZoom-nonlinear link from N3 link directly:

    http://cmbn-navigator.uio.no/navigator/filmstripzoom/filmstripzoom.html?atlas=200000&series=5946&preview=WHSRatv2Preview.png
                     https://www.nesys.uio.no/NonLinTest/filmstripzoom.html?atlas=200000&series=5946&preview=WHSRatv2Preview.png

Having the links aligned it can be observed that starting from `filmstripzoom.html` the two links are identical. Also, in front of `filmstripzoom.html`, the simple base URL `https://www.nesys.uio.no/NonLinTest/` was inserted. So if someone needs to convert a number of LZ links to LZ-nl, this may be a faster way than via the login page.

## Extra features, explanations:

 * LZ-nl actually does not need the `preview` parameter, https://www.nesys.uio.no/NonLinTest/filmstripzoom.html?atlas=200000&series=5946 is enough
 * parameters are separated by ampersand (`&`)
 * `atlas` parameter comes from the N3 identifiers provided in https://github.com/Neural-Systems-at-UIO/Navigator/wiki/Atlas-naming-convention (last column in the table). A public copy of that page can be found at https://wiki.uio.no/projects/navigator3/index.php/Atlas_naming_convention if necessary
 * optional parameter `opacity=<0-100>`: overlay opacity in percents (with 10 percent granularity). `0`: overlay is not visible at all, `90`: overlay is almost fully opaque, `100`: overlay is not fully opaque but switches to outline (this is the default mode). Example: [https://www.nesys.uio.no/NonLinTest/filmstripzoom.html?atlas=200000&series=5946&**`opacity=50`**](https://www.nesys.uio.no/NonLinTest/filmstripzoom.html?atlas=200000&series=5946&opacity=50)
 * optional parameter `view`: disables user interaction with overlay (annotation controls and the landmark pins are both hidden), and also hides atlas overlay in the filmstrip (atlas overlay in filmstrip is not using the nonlinear distortions, something what some viewers may object about). LZ-nl automatically loads nonlinear registration when available, such as in case of [https://www.nesys.uio.no/NonLinTest/filmstripzoom.html?atlas=200100&series=5946,5947&**`view`**](https://www.nesys.uio.no/NonLinTest/filmstripzoom.html?atlas=200100&series=5946,5947&view), that is how this viewer-only mode can be used. Registration data has to be deployed manually at the moment.