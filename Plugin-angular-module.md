To define your own angular module or application state from your plugin, you will need to add the controller and view files to the plugin distribution folder and to load the controller js file by adding it to the manifest.json file -> module.js array.
## Add your own angular module
The way to create and add an angular module for WebVella ERP, is no different than creating a simple angular module. Here are the specific steps of doing that:

1. You need to create a "module-name.module.js" and "module-name.view.html" files in your root plugin folder (WebVella.ERP.Web -> wwwroot -> your-plugin-folder). To define the module js you can use a template like:

```javascript
(function () {
	'use strict';

	angular
        .module('webvellaProjects', ['ui.router'])
        .config(config)
		.run(run)
        .controller('WebVellaProjectsBaseController', controller);

	//#region << Configuration >>
	config.$inject = ['$stateProvider'];
	function config($stateProvider) {
		$stateProvider.state('webvella-projects-base', {
			abstract: false,
			url: '/plugins/webvella-projects/sample-state-name',
			views: {
				"contentView": {
					controller: 'WebVellaProjectsBaseController',
					templateUrl: '/plugins/webvella-projects/base.view.html',
					controllerAs: 'baseCtrl'
				}
			},
			resolve: {
				pageTitle: function () {
					return GlobalCompanyName;
				}
			}
		});
	};

 	run.$inject = ['$log', '$rootScope', 'webvellaCoreService', '$translate'];
	function run($log, $rootScope, webvellaCoreService, $translate) {}

	controller.$inject = ['$log', '$rootScope','$timeout'];
	function controller($log, $rootScope, $timeout) {
		var baseCtrl = this;
	}
})();
```

If you follow the default layout, the view template html could be as:
```html
<div id="wrapper">
    <div id="sidebar" class="hidden-xs" ui-view="sidebarView"  ng-cloak></div>
    <div id="content">
        <div id="page-topnav" ui-view="topnavView"  ng-cloak></div>
        <div id="page-content" ui-view="contentView"  ng-cloak></div>
    </div>
</div>
```

## Extend the current angular application by adding a new state
## Overriding an existing angular state