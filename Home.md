This is an extension for PresideCMS that provides APIs and a methodolgy for creating user customizable dashboard interfaces in Preside admin.

## Installation

Install with:

```
box install preside-ext-admin-dashboards
```

## Rendering a dashboard

Admin dashboards are made up of "widgets" that a user can configure to show stats, summaries, etc. To render a dashboard, you can use the `renderAdminDashboard()` helper, providing an _arbitrary but unique_ dashboard ID that identifies a unique dashboard, an array of widget IDs and an optional column count (default 2, valid options are 1, 2, 3 or 4):

```
#renderAdminDashboard( 
      dashboardId = "mainAdminDashboard"
    , widgets     = [ "latestNews", "topStories", "yourTasks" ]
    , columnCount = 3
)#
```

## Creating dashboard widgets

An admin dashboard widget is created in three parts; a handler for rendering a widget and running any custom permissioning logic, an i18n properties file for labels and icons, and a preside form for providing any user editable config for the widget. 

For example, if you had a widget called `latestNews`, you would have the following files:

```
/i18n/admin/admindashboards/widgets/latestNews.properties
/forms/admin/admindashboards/widgets/latestNews.xml
/handlers/admin/admindashboards/widgets/LatestNews.cfc
```

And they might look like this:

```
// /i18n/admin/admindashboards/widgets/latestNews.properties
title=Latest news
description=See below for latest news articles for you to read.
iconClass=fa-newspaper orange

field.category.title=Category
```

```
// /forms/admin/admindashboards/widgets/latestNews.xml
<?xml version="1.0" encoding="UTF-8"?>
<form i18nBaseUri="admin.admindashboards.widget.latestNews:">
	<tab id="default">
		<fieldset id="default" sortorder="10">
			<field name="category" control="objectpicker" object="category" />
		</fieldset>
	</tab>
</form>
```

```
// /handlers/admin/admindashboards/widgets/LatestNews.cfc
component {


	// You MUST implement a render() method with which to render
	// the content
	private string function render( event, rc, prc, args={} ) {
		// notice args.config, this is the user configured config from the config form
		args.latestNews = getModel( "newsService" ).getLatestNews( category=args.config.category ?: "" )
		return renderView( view="/admin/admindashboards/widgets/latestNews", args=args );
	}

	// An OPTIONAL permissions checking handler that returns true or false
	private boolean function hasPermission( event, rc, prc, args={} ) {
		return true;
	}
}
```

