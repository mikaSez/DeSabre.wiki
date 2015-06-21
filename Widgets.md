# Widgets

All visual side of the site is made of widgets. 
Those are small, ideally (but in this case rarely) independent entities you can assemble to make a page. 


## What it looks like ? 
A common page of the application has this form : 

```html
<div id="wrapper">
    <div th:include="fragments/navigation :: navigation"></div>
    <div id="page-wrapper">
        <div class="row">
            <div class="col-lg-12">
                <h1 class="page-header">Accueil</h1>
            </div>
        </div>
        <div class="row">
	        <div th:include="fragments/widget :: widgetBox"></div>
	        <div th:include="fragments/widget :: widgetNews"></div>
	        <div th:include="fragments/widget :: widgetTimeline"></div>
	    </div>
    </div>
</div>
```
It makes it pretty concise (but not personnalisable, which will happen one day...).

Each included fragment has this form : 

```html 
<div th:fragment="widgetBox">
    <div id="widgetBox"></div>
    <script type="text/jsx" src="/javascript/components/react-widgetbox.js"></script>
</div>
```

### Advantages 
* widget javascript is loaded only went the widget is needed
* widget can be included with one single command

### Disadvantage
* each widget can be present only once on each page.

## Widget code 

Each widget has it's own file, which is good for small widgets (*sick* FormWidget... It really needs require.js)
Each widget is also hard-attached to an Id (...)


## Java side  

Usually it needs only data, each java side will be looked in detail in their widget sections. 






