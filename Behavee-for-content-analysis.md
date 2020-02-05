Following document describes the process and components needed for integration of Behavee with any content media content solution. Behavee for media content, provides multiple levels of integration according to Partner (subject running media content channel) needs.
For getting of all Behavee benefits including influence statistics, content attractivity calculations, channel performance and ability to increase revenue and conversions, all following Behavee components must be integrated.
Picture below depicts what components need to be integrated.

![](https://github.com/behaveeorg/documentation/blob/master/images/BehaveeIntegrationComponents-Non%20e-commerce.jpg)
_[Diagram resource](https://www.draw.io/#G1N_Ok_ZBF_wvC0fCOMOrpA4uLhnFBIEK8)_

## 1. Behavee basic tracking
To enable basic tracking Partner needs to integrate following script to it pages:
```javascript
var _paq = _paq || [];
_paq.push(['setRequestMethod', 'POST']);
_paq.push(['setDocumentTitle', document.domain + "/" + document.title]);
_paq.push(['setCookieDomain', 'https://partnerSite']);
_paq.push(['enableLinkTracking']);
(function() {
var r=document.domain;
var u="https://analytics.behavee.com/";
_paq.push(['setTrackerUrl', u+'api/'+r+'/index.php']);
_paq.push(['setSiteId', '232']);
var d=document, g=d.createElement('script'), s=d.getElementsByTagName('script')[0];
g.type='text/javascript'; g.async=true; g.defer=true; g.src=u+'assets/scripts/'+r+'.js';
s.parentNode.insertBefore(g,s);
})();
```
## 2. Behavee form value tracker
To enable tracking and analysis of values in Company forms (e.g. Customer e-mails, Phone numbers, addresses etc...), Company needs to integrate following script to each analysed form. Element id represents the ID of tracked form field (e.g. firstName).

```javascript
if (window._paq && window._paq !== null) {
    document.getElementById("firstname").addEventListener('blur', function (evt) {
        _paq.push(['trackContentInteraction', 'inputBlur', this.id, this.value, '']);
    });
    document.getElementById("lastname").addEventListener('blur', function (evt) {
        _paq.push(['trackContentInteraction', 'inputBlur', this.id, this.value, '']);
    });
    document.getElementById("company").addEventListener('blur', function (evt) {
        _paq.push(['trackContentInteraction', 'inputBlur', this.id, this.value, '']);
    });
    document.getElementById("telephone").addEventListener('blur', function (evt) {
        _paq.push(['trackContentInteraction', 'inputBlur', this.id, this.value, '']);
    });
    document.getElementById("e-mail").addEventListener('blur', function (evt) {
        _paq.push(['trackContentInteraction', 'inputBlur', this.id, this.value, '']);
    });
    document.getElementById("note").addEventListener('blur', function (evt) {
        _paq.push(['trackContentInteraction', 'inputBlur', this.id, this.value, '']);
    });
    /*
    Add id to 
    document.getElementById("id-of-submit-button").addEventListener('click', function (evt) {
        _paq.push(['trackContentInteraction', 'formSubmit', this.id, '', 'https://www.partnerPage.com/formPage);
    });
    */
}
```
