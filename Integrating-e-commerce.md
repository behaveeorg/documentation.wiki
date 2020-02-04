Following document describes the process and components needed for integration of Behavee with any e-commerce solution. Behavee for e-commerce, provides multiple levels of integration according to Partner (subject having the e-commerce solution) needs.
For getting of all Behavee benefits including sales statistics, product attractivity calculations, channel performance and ability to increase revenue and conversions, all Behavee components must be integrated.
Picture below depicts what components need to be integrated.

![](https://github.com/behaveeorg/documentation/blob/master/images/BehaveeIntegrationComponents-E-commerce.jpg)
_[Diagram resource](https://www.draw.io/#G1N_Ok_ZBF_wvC0fCOMOrpA4uLhnFBIEK8)_

## 1. Behavee basic tracking
TODO - describe script

## 2. Behavee e-commerce
TODO - describe script

## 3. Behavee product catalog
TODO - provide the API URL or XML and store for uploading product catalog

## 4. Behavee form value tracker

`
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
        _paq.push(['trackContentInteraction', 'formSubmit', this.id, '', 'https://www.behavee.com/kontakt);
    });
    */
}
`
