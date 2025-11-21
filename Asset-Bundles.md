# Purpose

The Asset Catalog Editor and Asset Loading System Asset Bundles provide a modular pipeline for managing, building, and dynamically loading asset bundles in Unity. It replaces Unity Addressables with a custom, scriptable, and local/remote configurable alternative that is convenient when working with multiple catalogs of varying configurations. 

Asset bundles are set up in the two supporting Unity projects (VHUnityHDRP-Addressables and VHUnityURP-Addressables), for use in end-user facing projects, like the two provided examples: VHUnityHDRP and VHUnityURP.

# Organization

Editor Layer (AssetCatalogEditor):

* Configured in AssetCatalogWindow.cs found in ride.core/Editor  
* AssetCatalogEditor window for creating/editing asset groups.  
* Persistent state stored in the AssetCatalogProfile scriptable object (Assets/AssetCatalogData/AssetCatalogProfile) and the BuildSummaryProfile.json in the Application.persistentDataPath

Runtime Layer (AssetLoadingSystemAssetBundles):

* Asynchronously loads catalogs and assets by unique name or label list.  
* Supports local and remote paths via signed bundle URLs (e.g., AWS S3).  
  * Defaults to loading locally, then attempts to load remotely if local load fails  
* Caches loaded assets, tracks bundles, and allows for clean unloading.

# Approach

* Assets are manually assigned to named groups in the AssetCatalogEditor window.  
* Asset metadata (bundle name, labels, local/remote path prefixes) is serialized into JSON during the build process.  
* Each group generates its own catalog.json and set of bundles.  
* Bundles.hashes is used to track changes for the assets being built to avoid rebuilding assets that have not changed.  
* At runtime, catalogs are loaded via CatalogLoadInfo objects, enabling flexible control over which assets are available and how they are loaded.  
* Assets are loaded through interface IAssetLoadingSystem by name or label list.

# Usage

* In the Unity editor, open the Asset Catalog Editor window from the Ride > Asset Catalogs menu item.  
* Initialize the AssetCatalogData folder to initialize an empty AssetCatalogProfile object for persistent data tracking by using the “Create AssetCatalogData” button in the window.
  * <img width="1381" height="138" alt="image" src="https://github.com/user-attachments/assets/2ae55a03-011d-466f-8b5c-b671912b7104" />  
* Click the “+ Add New Asset Group” button in the top right to create your first asset group.  
  * <img width="1385" height="149" alt="image" src="https://github.com/user-attachments/assets/8d12029c-8146-4ad6-a540-efddc37e6e71" />
* Rename your group and adjust the local/remote prefix paths as needed. Note, renaming the group will automatically adjust the local and remote prefix paths for you. The current configuration has two prefix paths set as follows:  
  * Local: \[Application.persistentDataPath\]/AssetCatalogs/\[Group Name\]/\[Unity Version\]/\[Render Pipeline\]/\[Build Target\]/  
  * Remote: \[ride-owt S3 bucket\]/AssetCatalogs/\[Group Name\]/\[Unity Version\]/\[Render Pipeline\]/\[Build Target\]/  
    * Replace ride-owt S3 bucket link with your remote endpoint
    * <img width="1379" height="209" alt="image" src="https://github.com/user-attachments/assets/1d76516a-8393-47b8-a985-7f87789b7684" />
    * And after the name is changed to VH, note the changes in the path:  
    * <img width="1386" height="217" alt="image" src="https://github.com/user-attachments/assets/67f90c62-cbb8-49dd-8b85-7505dfd77927" />
* Add assets manually via drag and drop or programmatically using AssetCatalogUtils.  
  * <img width="1383" height="248" alt="image" src="https://github.com/user-attachments/assets/876cd3aa-7d32-4eb8-8e9f-a8355492cc0e" /> 
  * Note: assets have to be unique prefab instances and have a unique name within the same asset group.  
* Create and assign labels from the Assign Labels dropdown:  
  * <img width="326" height="108" alt="image" src="https://github.com/user-attachments/assets/19b8d7be-efa3-4ee0-ad15-7b8b2e5f72c0" />
  * Manage Labels… opens up the label editor which allows you to add or remove labels from the AssetCatalogProfile’s label list which spans across all asset groups.
  * <img width="412" height="180" alt="image" src="https://github.com/user-attachments/assets/cd34d4fb-f127-4dd1-a8c6-2821d402d6f4" />
  * Add a label by typing it out and clicking the \+ button then using the assign labels dropdown again to select the newly created label.
  * <img width="816" height="114" alt="image" src="https://github.com/user-attachments/assets/b301bac0-24db-46ba-8d79-d4b3c9a4c63d" />
  * A label list can be used to load the asset in place of its name, but it does not guarantee pointing to only a single asset like loading by name does.  
* Use BuildAssetBundlesAndCatalog() via the “Build Catalog and Bundles” button at the bottom of the AssetCatalogEditor window or via script to output catalog JSON and bundles to disk.  
  * See your build history with a snapshot of the catalog.json file in the Build Summary tab:  
  * <img width="1121" height="293" alt="image" src="https://github.com/user-attachments/assets/3bc45c86-f449-4386-8aad-59aef7f53e46" /> 
* Either keeps the bundles in your local path to have the files be loaded in locally, or upload the bundles and their manifest \+ the catalog.json file created per asset group to the designated remote location to allow for remote loading.  
* At runtime, initialize AssetLoadingSystemAssetBundles, pass in catalogs via inspector by passing in the catalog.json file directly, providing a local or remote path to the catalog.json file or via script, and load assets by label or name using configured RideCatalogAssets.  
  * <img width="537" height="234" alt="image" src="https://github.com/user-attachments/assets/96463b93-fc86-4c43-8816-106c6fd25222" />
  * <img width="540" height="244" alt="image" src="https://github.com/user-attachments/assets/4ebbbf10-0bf6-4919-962f-1356ae87cc7c" />

# Limitations

* Asset naming and prefab instances must be unique per asset group.  
* Asset label combinations do not guarantee unique references to assets when loading via label vs loading via asset name.  
* Bundle loading progress tracking is tracked in 10% intervals.

# Known Issues

* Editor UI does not currently support sorting/filtering in large catalogs.  
* WebGL loading of asset bundles requires a CORS update to AWS Lambda functions that are used when signing URLs to get passed browser securities.