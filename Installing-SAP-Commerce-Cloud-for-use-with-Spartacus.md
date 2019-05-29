The following instructions describe how to install and configure SAP Commerce Cloud release 1905 for use by a Spartacus storefront. This example uses the `b2c_acc_plus` recipe as an example, but you can use you own sample data or recipe.

The steps are:
1. Install a new instance of SAP Commerce Cloud using the `b2c_acc_plus` recipe
2. Configure SAP Commerce Cloud to accept OCC REST API calls

### Install a new instance of SAP Commerce Cloud using the `b2c_acc_plus` recipe

For more information concerning installation of SAP Commerce Cloud using recipes, see [this help document](https://help.sap.com/viewer/a74589c3a81a4a95bf51d87258c0ab15/1905/en-US/8c46c266866910149666a0fe4caeee4e.html?q=Installing%20SAP%20Commerce%20Using%20Installer%20Recipes).

1. Unzip the SAP Commerce Cloud zip archive.

   The zip archive for release 1905 starts with `CXCOMM1905###...`. This folder will be referred to as `CXCOMM*` for the rest of these instructions.

2. Open a terminal or command prompt window inside the `CXCOMM*\installer` folder.

3. Set up the recipe using the following command:

   ```./install.sh -r b2c_acc_plus -A local_property:initialpassword.admin=nimda```

   If you are using Windows, change `./install.sh` to `install.bat`.

   Note: Starting with release 1905, SAP Commerce Cloud releases do not contain a default admin password. You must specify a password when running recipe commands (as shown above), or in a file named `custom.properties` stored in `CXCOMM*\installer\customconfig`.

4. Initialize the system using the following command:

   ```./install.sh -r b2c_acc_plus -A local_property:initialpassword.admin=nimda initialize```

  Initialization of the out-of-the-box b2c_acc_plus recipe can take about 30 minutes.

5. Start the system with the following command:

   ```./install.sh -r b2c_acc_plus -A local_property:initialpassword.admin=nimda start``` 

6. Verify the system is working.
   - Display the console: https://localhost:9002
   - Display Backoffice: https://localhost:9002/backoffice
   - Display Accelerator Electronics storefront: https://localhost:9002/yacceleratorstorefront/?site=electronics



### Configure SAP Commerce Cloud to accept OCC REST API calls

https://help.sap.com/viewer/d0224eca81e249cb821f2cdf45a82ace/latest/en-US/627c92db29ce4fce8b01ffbe478a8b3b.html#loio4079b4327ac243b6b3bd507cda6d74ff

### Configure the CORS filter settings

https://help.sap.com/viewer/9d346683b0084da2938be8a285c0c27a/latest/en-US/8c91f3a486691014b085fb11c44412ff.html