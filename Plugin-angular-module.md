To define your own angular module or application state from your plugin, you will need to add the controller and view files to the plugin distribution folder and to load the controller js file by adding it to the manifest.json file -> module.js array.
## Add your own angular module
The way to create and add an angular module for WebVella ERP, is no different than creating a simple angular module. Here are the specific steps of doing that:

1.You need to create a "module-name.module.js" and "module-name.view.html" files in your root plugin folder (WebVella.ERP.Web -> wwwroot -> your-plugin-folder). To define the module js you can use a template like:

```javascript
(function () {
	'use strict';

	angular
        .module('webvellaProjects', ['ui.router'])
        .config(config)
		.run(run)
        .controller('WebVellaProjectsBaseController', controller);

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

2.Load the JS file from within your plugin's **manifest.json** file by adding its relative path to the "module.js" string array property. Example:
```javascript
{
...
	"module": {
		...
		"js": [
			"/plugins/webvella-projects/module-name.module.js"
		],
		...
 	}
...
}
```

3.Inject your module in the angular application. You can do this by adding the defined by you module name in the relevant "module.wvApp_injects" string array of the **manifest.json** file. Example

```javascript
{
...
	"module": {
		...
		"wvApp_injects": [ "webvellaProjects" ]
	}
...
}
```

## Extend the current angular application by adding a new state
You can extend one of the system modules (webvellaAreas, webvellaDesktop, webvellaCore or webvellaAdmin) with additional state or controller. As the views and lists are in the webvellaAreas this is probably the module you will need to extend. To do that you will need:

1.You need to create a "module-name.module.js" and "module-name.view.html" files in your root plugin folder (WebVella.ERP.Web -> wwwroot -> your-plugin-folder). To define new controller you can use a template like:

```javascript
(function () {
	'use strict';
	angular
    .module('webvellaAreas')
	.controller('BugDetailsCommentListController', BugDetailsCommentListController);

	BugDetailsCommentListController.$inject = ['$log', '$http', 'wvAppConstants', '$timeout', 'ngToast', '$filter', 'webvellaCoreService', '$uibModal','$rootScope'];
	function BugDetailsCommentListController($log, $http, wvAppConstants, $timeout, ngToast, $filter, webvellaCoreService, $uibModal,$rootScope) {

		var pluginCtrl = this;
		//Your code here
	};

})();
```

To define new state or override existing, you can use a template like:

```javascript
(function () {
	'use strict';
	angular
    .module('webvellaAreas')
	.config(config)
	.controller('BugDetailsCommentListController', BugDetailsCommentListController);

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
	
	BugDetailsCommentListController.$inject = ['$log', '$http', 'wvAppConstants', '$timeout', 'ngToast', '$filter', 'webvellaCoreService', '$uibModal','$rootScope'];
	function BugDetailsCommentListController($log, $http, wvAppConstants, $timeout, ngToast, $filter, webvellaCoreService, $uibModal,$rootScope) {

		var pluginCtrl = this;
		//Your code here
	};

})();
```

IMPORANT: If you are defining or overriding a state, you will need to create a template html file as advised in the module creation section

2.Load the JS file from within your plugin's **manifest.json** file by adding its relative path to the "module.js" string array property. Example:
```javascript
{
...
	"module": {
		...
		"js": [
			"/plugins/webvella-projects/module-name.module.js"
		],
		...
 	}
...
}
```