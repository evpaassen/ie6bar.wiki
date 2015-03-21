

# Configuration & Customization #
IE6Bar has some configuration options, which should provide you an easy interface to customize the behaviour of the bar a little bit. Examples of customizations are _text messages_, _supported browsers_ and _cookie expiration time_.

The configuration options can be set in the _ie6bar/js/iebar.js_ (or _ie6bar/js/iebar.min.js_) file. Here you see an example of how the configuration options can be used to translate the bar:

```
$(document).ready(
	function() {
		/*
		 * Example configuration: Dutch translation.
		 */
		var options = {
			txtTitle:	"We merken dat je met Internet Explorer 6 surft, maar deze browser wordt door ons niet meer ondersteund...",
			txtSubTitle:	"Daarom raden we je sterk aan te upgraden naar een modernere browser, zoals bijvoorbeeld Internet Explorer 8.",
			txtMoreInfo:	"Meer informatie",
			txtExplanation:	"Onderstaande vijf browsers worden w&eacute;l ondersteund. <strong>Klik op een logo om te upgraden.</strong>",
			txtClose:	"Sluiten en niet meer weergeven",
			
			urlIE:		"http://www.microsoft.com/netherlands/windows/internet-explorer/",
			urlSafari:	"http://www.apple.com/nl/safari/download/"
		};
		
		// Create a new ie6Bar-object and initialize the bar.
		var i6b = new ie6Bar(options);
		i6b.initialize();
	}
);
```

You can find a list with all configuration directives you can use below.

## List of configuration directives ##
### Layout ###
| `overlay` _(boolean)_ | Determines whether the bar should appear as an overlay on top of the page.<br />Default: `false`<br />Note that in v1.1, this setting was false by default. |
|:----------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `contentWidth` _(int)_ | The width in pixels of the container div containing all text and buttons. Needed for centering the content of the bar.<br />The `contentWidth`-property is shown in the image below as the width of the yellow rectangle.<br /><em>Note: the height of the rectangle is set automatically.</em><br />Default: `700`<br /><br />![http://img.evpwebdesign.nl/ie6bar/contentWidth.png](http://img.evpwebdesign.nl/ie6bar/contentWidth.png) |

### Text messages ###
| `txtTitle` _(string)_ | The large title text that appears in the bar.<br />Default: `"We see you use Internet Explorer 6, but we can no longer support this browser..."` |
|:----------------------|:-------------------------------------------------------------------------------------------------------------------------------------------------|
| `txtSubTitle` _(string)_ | The smaller subtitle text that appears just under the title text in the bar.<br />Default: `"That's why we strongly recommend you to upgrade to a more modern browser, like Internet Explorer 8."` |
| `txtMoreInfo` _(string)_ | The small text that appears on the bottom of the non-expanded bar.<br />Default: `More information"` |
| `txtExplanation` _(string)_ | The small text that appears in place of txtMoreInfo when the bar expands.<br />Default: `"The five browsers below are supported. <strong>Click on a logo to upgrade.</strong>"` |
| `txtClose` _(string)_ | The tooltip text of the close button.<br />Default: `"Close and don't show again"` |

### Supported browsers ###
| `txtIE` _(string)_ | The text that appears under the Internet Explorer logo on the button.<br />Default: `"Internet Explorer 7+"` |
|:-------------------|:-------------------------------------------------------------------------------------------------------------|
| `urlIE` _(string)_ | The URL the Internet Explorer upgrade button should point to.<br />Default: `"http://www.microsoft.com/windows/internet-explorer/"` |
| `txtFirefox` _(string)_ | The text that appears under the Firefox logo on the button.<br />Default: `"Mozilla Firefox 3.0+"` |
| `urlFirefox` _(string)_ | The URL the Firefox upgrade button should point to.<br />Default: `"http://www.firefox.com/"` |
| `txtChrome` _(string)_ | The text that appears under the Google Chrome logo on the button.<br />Default: `"Google Chrome 3.0+"` |
| `urlChrome` _(string)_ | The URL the Chrome upgrade button should point to.<br />Default: `"http://chrome.google.com/"` |
| `txtSafari` _(string)_ | The text that appears under the Safari logo on the button.<br />Default: `"Safari 3+"` |
| `urlSafari` _(string)_ | The URL the Safari upgrade button should point to.<br />Default: `"http://www.apple.com/safari/download/"` |
| `txtOpera` _(string)_ | The text that appears under the Opera logo on the button.<br />Default: `"Opera 9.5+"` |
| `urlOpera` _(string)_ | The URL the Opera upgrade button should point to.<br />Default: `"http://www.opera.com/download/"` |

### Cookie control ###
| `cookieName` _(string)_ | Name of the cookie that is set when closing the bar.<br />Default: `"ie6bar"` |
|:------------------------|:------------------------------------------------------------------------------|
| `cookieDays` _(int)_ | The number of days after which the cookie will expire. After the cookie has been expired the bar will be shown, until it is closed again.<br />Default: `28` |