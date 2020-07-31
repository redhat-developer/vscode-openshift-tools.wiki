# Migration Guide to OpenShift Connector v0.1.0 or higher

## When migration is required

Migration is required only if you are updating previously installed version of the extension and have application created with previous version running in your remote or local cluster.

## Why migration is required

This extension uses OpenShift Do, in short `odo`, CLI tool to create your application and deploy it to OpenShift cluster. Each new release of the extension uses latest version of `odo` available at the time of release.  Until this new release of OpenShift Connector Extension v0.1.0 `odo` releases it used were backward compatible. It means you would only required to download specific version of `odo` after extension update to continue your work. This release uses `odo` v1.0.0-beta5 which is not backward compatible with previous releases.

After installing update you will not be able to see previously created applications, components and services in OpenShift Application Explorer view and won't be able to deploy them again until you finish migration.

## Migration steps

Migration consists of three steps:
* Update components and services deployed to cluster to make them visible in OpenShift Application Explorer View.
* Import component's configuration to workspace.
* Undeploy imported components before pushing them to the cluster.

### Update resources in cluster

#### Starting from v0.1.0 and up till v0.1.4

When new version of extension accesses cluster first time it checks if there are any components or services deployed using previous version. If any resources created with previous version detected, request for update appears.

#### Starting from v0.1.5 and newer

The extension does not check if there are any components or services in cluster that require migration to work with new release. To start migration use command `OpenShift: Migrate Components created with Extension v0.0.23 or earlier` from command palette.

#### Starting from v0.1.6 and newer

The migration command is removed. If you need to migrate your component, please install extension v0.1.5 and execute migration command `OpenShift: Migrate Components created with Extension v0.0.23 or earlier` from command palette.

> WARNING !!! Backup your cluster resources from all accessible projects before continue

![image](https://user-images.githubusercontent.com/620330/65012608-d6316480-d8cc-11e9-992b-b1175e9a2781.png)

In request for update you have several option to continue:
* `Update` - start migration
* `Don't check again` - skip migration and prevent this dialog to appear again next time
* `Help` - read this document, before continue
* `Cancel` - cancel migration and let it appear next time you restart extension or refresh OpenShift Application Explorer View

Select `Update` option to start migration. During migration only resources with specific labels are updated. Migration will convert old labels to new ones that compatible with odo `v1.0.0-beta5` release. That will make all component and services created with previous version of extension visible in OpenShift Application Explore View.

In this extension release to create and work with Component you need so called 'context' folder, where component's configuration is stored. Depending on context folder presence in current workspace and component deployment status, tree nodes representing componentd in OpenShift Application Explorer view can have different status description:
* not pushed - you have context folder for component in workspace, but component is not deployed to cluster;
* pushed - you have context folder for component in workspace and component is deployed to cluster;
* no context - you have no context folder for component in workspace and component is deployed to cluster.

### Import component configuration into workspace folder

After update your components and services will appear in OpenShift Application Explorer view with old name and `no context` description, because they are pushed to cluster with previous extension release and have no context folder associated with them added to workspace yet. Most of commands are not available for component in `no context` state until you import it into workspace using 'Import' command.

![image](https://user-images.githubusercontent.com/620330/65019860-e5baa880-d8e0-11e9-83e8-69929cb6b2c7.png)

### Undeploy components before pushing again

After importing component's configuration into workspace the component changes state from 'no context' to `pushed` and all usual commands like `Push` are available from tree node context menu. When you try to push component's changes for the first time after migration you will see this request to undeploy component from cluster.

![image](https://user-images.githubusercontent.com/620330/65012790-81dab480-d8cd-11e9-9d38-9661da621b48.png)

This is required step, because new release is not backward compatible and cannot execute `Push` command for the components `pushed` to cluster using previous release of the extension. Run 'Undeploy' command and push your component to the cluster again to finish migration process.
