	require_once("$IP/extensions/VisualEditor/VisualEditor.php");

	// OPTIONAL: Enable VisualEditor in other namespaces
	// By default, VE is only enabled in NS_MAIN
	//$wgVisualEditorNamespaces[] = NS_PROJECT;

	// Enable by default for everybody
	$wgDefaultUserOptions['visualeditor-enable'] = 1;

	// Don't allow users to disable it
	$wgHiddenPrefs[] = 'visualeditor-enable';

	// OPTIONAL: Enable VisualEditor's experimental code features
	//$wgVisualEditorEnableExperimentalCode = true;
	$wgVisualEditorParsoidURL = 'http://localhost:8000';

	// if you have a private wiki you will need these lines to enable parsoid to access 
	// the mediawiki api (these settings must follow all other group permission settings)
	if ( $_SERVER['REMOTE_ADDR'] == '127.0.0.1' ) {
	 $wgGroupPermissions['*']['read'] = true;
	 $wgGroupPermissions['*']['edit'] = true;
	}
