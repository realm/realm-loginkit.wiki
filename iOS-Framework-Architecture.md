# Realm LoginKit iOS Framework Architecture

## Design Goal

To handle all of the necessary user interactions needed to log into a Realm Object Server instance. The ultimate goal of this library is to handle all of the logic necessary to produce a `RLMSyncUser` object, regardless of the authentication provider used.

## Features
* An advanced UI for allowing users to input credentials, and to then have them sent to the Realm Object Server.
* Logic to allow the UI to remember user credentials if desired, and to store them securely.
* An alternative mode where users can register new accounts, with all the standard validation mechanisms.
* A modular API to allow custom authentication providers to take over the validation and submission logic.
* Light and Dark modes depending on the app color scheme.
* Compatible with all iOS device size classes, and able to transition to each one on the fly.

## Major Classes

### View Controllers
* `LoginViewController` - The main user facing class of this framework. When presented, this view controller will present a login form to the user.

### Views
* 'LoginView' - This view serves as the `view` property of `LoginViewController`. It was created in order to pull as much view management logic out of `LoginViewController` as possible.
* `LoginHeaderView` - Manages all of the subviews displayed above the table cells in `LoginViewController`. This is mainly just the Realm logo view at present.
* `LoginFooterView` - All of the subviews below the table view. At present, the 'Login' button, and the 'Register New Account' button.
* `RealmLogoView` - A view that renders the Realm logo with Core Graphics. This is much preferable to using an image as it can be rendered at any size as needed.
* `LoginTableDataSource` - Technically a model, but a dedicated object that serves as the `dataSource` for the main table view in `LoginViewController`. This model manages setting up each cell and managing the state when swapping between 'registering' and 'logging in'.

### Models
* `LoginCredentials` - Realm models for persisting previously entered login credentials to an encrypted local Realm.
* `LoginFormValidation` - A model class conforming to `LoginCredentialsValidationProtocol`, this object can be overridden by third party objects that can control the validation of user input. The main reasoning behind this is to provide an easy way to provide custom validation rules for credentials (eg, if passwords require a certain number of numbers or special characters).
* `LoginViewControllerTransitioning` - A class that conforms to `UIViewControllerAnimatedTransitioning`, it handles all of the set-up logic and animation when presenting `LoginViewController`. This manages the custom presentation animation where the table slides up, while the background fades out.

## External Dependencies

* `TORoundedTableView` - A third party library by Tim Oliver, this library overrides `UITableView` and makes it behave like it does in Settings.app, with rounded corners. This allows the cells of `LoginViewController` to be placed in the middle of the screen when shown on iPads, without being stretched edge-to-edge. The library was recently updated to work properly on iOS 11, including iPhone X.
* `Realm` - Realm LoginKit only imports the Objective-C version of Realm. This is because the library has been specifically designed and developed to also work in Objective-C based apps, of which importing RealmSwift would be an unwieldy dependency.

