# Xamarin Community Toolkit Features

This page documents the features for the following Toolkits:
- [`Xamarin.CommunityToolkit`](#Xamarin-community-toolkit-features)
  - [Behaviors](#behaviors)
  - [Converters](#converters)
  - [Effects](#effects)
  - [Helpers](#helpers)
  - [Object Model](#object-model)
  - [Platform Configuration](#platform-configuration)
  - [Views](#views)
- [`Xamarin.CommunityToolkit.Markup`](#Xamarin-community-toolkit-markup-features)

## Xamarin Community Toolkit Features

### Behaviors

#### Animations

| Feature | Description | Documentation |
| ------- | ----------- | ------------- |
| AnimationBehavior | A `Behavior` that allows `TapGestureRecognizer` to be used as `ICommand AnimateCommand` | TBD | 
| CharactersValidationBehavior | A behavior that allows the user to validate text input depending on specified parameters | [`CharactersValidationBehavior`](https://docs.microsoft.com/en-us/xamarin/community-toolkit/behaviors/charactersvalidationbehavior?WT.mc_id=mobile-43581-bramin)
| FadeAnimation | Fade Out then Fade In a `VisualElement ` | TBD |
| FlipHorizontalAnimation | Rotate a `VisualElement ` around its x-axis | TBD |
| FlipVerticalAnimation | Rotate a `VisualElement ` around its y-axis | TBD |
| RotateAnimation | Rotate a `VisualElement ` around its z-axis | TBD | 
| ScaleAnimation | Increase the size of a `VisualElement `, then return it to its original size | TBD |
| SetFocusOnEntryCompletedBehavior | An attached property for entries that allows the user to specify what `VisualElement` should gain focus after the user completes that entry | [`SetFocusOnEntryCompletedBehavior`](https://docs.microsoft.com/xamarin/community-toolkit/behaviors/setfocusonentrycompletedbehavior?WT.mc_id=mobile-43581-bramin) |
| ShakeAnimation | Shake a `VisualElement ` left and right | TBD |

#### Attached Behaviors

| Feature | Description | Documentation |
| ------- | ----------- | ------------- |
| SetFocusOnEntryCompletedBehavior | An attached property for entries that allows the user to specify what `VisualElement` should gain focus after the user completes that entry | [`SetFocusOnEntryCompletedBehavior`](https://docs.microsoft.com/xamarin/community-toolkit/behaviors/setfocusonentrycompletedbehavior?WT.mc_id=mobile-43581-bramin) |

#### Validators

| Feature | Description | Documentation |
| ------- | ----------- | ------------- |
| EmailValidationBehavior | A behavior that allows the user to validate text input depending on specified parameters | [`CharactersValidationBehavior`](https://docs.microsoft.com/xamarin/community-toolkit/behaviors/charactersvalidationbehavior?WT.mc_id=mobile-43581-bramin) | 
| CharactersValidationBehavior | A behavior that allows users to determine whether or not text input is a valid e-mail address | [`EmailValidationBehavior `](https://docs.microsoft.com/en-us/xamarin/community-toolkit/behaviors/emailvalidationbehavior?WT.mc_id=mobile-43581-bramin) | 
| MultiValidationBehavior | A behavior that allows the user to combine multiple validators to validate text input depending on specified parameters | [`MultiValidationBehavior `](https://docs.microsoft.com/xamarin/community-toolkit/behaviors/multivalidationbehavior?WT.mc_id=mobile-43581-bramin) | 
| NumericValidationBehavior | A behavior that allows the user to determine if text input is a valid numeric value | [`NumericValidationBehavior`](https://docs.microsoft.com/xamarin/community-toolkit/behaviors/numericvalidationbehavior?WT.mc_id=mobile-43581-bramin) | 
| RequiredStringValidationBehavior | A behavior that allows the user to determine if text input is equal to specific text | [`RequiredStringValidationBehavior`](https://docs.microsoft.com/xamarin/community-toolkit/behaviors/requiredstringvalidationbehavior?WT.mc_id=mobile-43581-bramin) | 
| TextValidationBehavior | A behavior that allows the user to validate a given text depending on specified parameters | [`TextValidationBehavior `](https://docs.microsoft.com/xamarin/community-toolkit/behaviors/textvalidationbehavior?WT.mc_id=mobile-43581-bramin) | 
| UriValidationBehavior | A behavior that allows users to determine whether or not text input is a valid URI | [`UriValidationBehavior`](https://docs.microsoft.com/xamarin/community-toolkit/behaviors/urivalidationbehavior?WT.mc_id=mobile-43581-bramin) | 

#### Other

| Feature | Description | Documentation |
| ------- | ----------- | ------------- |
| EventToCommandBehavior | A behavior that allows the user to invoke an `ICommand` through an event | [`EventToCommandBehavior `](https://docs.microsoft.com/xamarin/community-toolkit/behaviors/eventtocommandbehavior?WT.mc_id=mobile-43581-bramin) | 
| ImpliedOrderGridBehavior | Enables you to automatically assign a `Grid` row and column to a view based on the order the view is added to the `Grid`  | [`ImpliedOrderGridBehavior`](https://docs.microsoft.com/xamarin/community-toolkit/behaviors/impliedordergridbehavior?WT.mc_id=mobile-43581-bramin) | 
| MaskedBehavior | A behavior that allows the user to define an input mask for data entry | [`MskedBehavior`](https://docs.microsoft.com/xamarin/community-toolkit/behaviors/maskedbehavior?WT.mc_id=mobile-43581-bramin) | 
| MaxLengthReachedBehavior | A behavior that allows the user to trigger an action when a user has reached the maximum length allowed on an `InputView` | [`MaxLengthReachedBehavior `](https://docs.microsoft.com/xamarin/community-toolkit/behaviors/maxlengthreachedbehavior?WT.mc_id=mobile-43581-bramin) | 
| ProgressBarAnimationBehavior | A behavior that animates a `ProgressBar` | TBD | 
| UserStoppedTypingBehavior | A behavior that allows the user to trigger an action when a user has stopped data input any `InputView` | [`UserStoppedTypingBehavior `](https://docs.microsoft.com/en-us/xamarin/community-toolkit/behaviors/userstoppedtypingbehavior?WT.mc_id=mobile-43581-bramin) | 

### Converters

| Feature | Description | Documentation |
| ------- | ----------- | ------------- |
| BoolToObjectConverter | Converts boolean to object and vice versa | [`BoolToObjectConverter `](https://docs.microsoft.com/xamarin/community-toolkit/converters/booltoobjectconverter?WT.mc_id=mobile-43581-bramin) | 
| ByteArrayToImageSourceConverter | Converts the incoming value from `byte[]` and returns the object of a type `ImageSource` or vice versa | [`ByteArrayToImageSourceConverter `](https://docs.microsoft.com/xamarin/community-toolkit/converters/bytearraytoimagesourceconverter?WT.mc_id=mobile-43581-bramin) | 
| ColorToBlackOrWhiteConverter | Converts the incoming value from `Color` and returns the object of a type `Color` | TBD | 
| ColorToByteAlphaConverter | Converts the incoming value from `Color` and returns the object of a type `byte` | 
| ColorToRgbStringConverter | Converts the incoming value from `Color` and returns the object of a type `string` | TBD | 
| CompareConverter | Converts an object that implements `IComparable` to an object or a boolean based on a comparison | [`CompareConverter`](https://docs.microsoft.com/xamarin/community-toolkit/converters/compareconverter?WT.mc_id=mobile-43581-bramin) |
| DateTimeOffsetConverter | Converts `DateTimeOffset` to `DateTime` and back | [`DateTimeOffsetConverter `](https://docs.microsoft.com/xamarin/community-toolkit/converters/datetimeoffsetconverter?WT.mc_id=mobile-43581-bramin) |
| DoubleToIntConverter | Converts `double` to `int` and vice versa | [`DoubleToIntConverter `](https://docs.microsoft.com/xamarin/community-toolkit/converters/doubletointconverter?WT.mc_id=mobile-43581-bramin) |
| EnumToBoolConverter | Convert an `Enum` to corresponding `bool` | [`EnumToBoolConverter `](https://docs.microsoft.com/xamarin/community-toolkit/converters/enumtoboolconverter?WT.mc_id=mobile-43581-bramin) |
| EnumToIntConverter | Converts an `Enum` to its underlying `int` value | [`EnumToIntConverter `](https://docs.microsoft.com/xamarin/community-toolkit/converters/enumtointconverter?WT.mc_id=mobile-43581-bramin) |
| EqualConverter | Checks whether the incoming value equals the provided parameter | [`EqualConverter `](https://docs.microsoft.com/xamarin/community-toolkit/converters/equalconverter?WT.mc_id=mobile-43581-bramin) |
| ImageResourceConverter | Converts embedded image resource ID to it ImageSource | TBD |
| IndexToArrayItemConverter | Converts an `int` index to corresponding array item and vice versa | [`IndexToArrayItemConverter `](https://docs.microsoft.com/xamarin/community-toolkit/converters/indextoarrayitemconverter?WT.mc_id=mobile-43581-bramin) |
| IntToBoolConverter | Converts an `int` to corresponding `bool` and vice versa | [`IntToBoolConverter`](https://docs.microsoft.com/xamarin/community-toolkit/converters/inttoboolconverter?WT.mc_id=mobile-43581-bramin) |
| InvertedBoolConverter | Converts true to false and false to true. Simple as that! | [`InvertedBoolConverter`](https://docs.microsoft.com/xamarin/community-toolkit/converters/invertedboolconverter?WT.mc_id=mobile-43581-bramin) |
| IsInRangeConverter | Checks if the value is between minValue and maxValue, returning true if the value is within the range and false if the value is out of the range | [`IsInRangeConverter`](https://docs.microsoft.com/xamarin/community-toolkit/converters/isinrangeconverter?WT.mc_id=mobile-43581-bramin) |
| IsNotNullOrEmptyConverter | Converts the incoming value to a `bool` indicating whether or not the value is not null and not empty. | [`IsNotNullOrEmptyConverter`](https://docs.microsoft.com/xamarin/community-toolkit/converters/isnotnulloremptyconverter?WT.mc_id=mobile-43581-bramin) |
| IsNullOrEmptyConverter | Converts the incoming value to a `bool` indicating whether or not the value is null or empty | [`IsNullOrEmptyConverter`](https://docs.microsoft.com/xamarin/community-toolkit/converters/isnulloremptyconverter?WT.mc_id=mobile-43581-bramin) |
| ItemSelectedEventArgsConverter | Converts/Extracts the incoming value from `SelectedItemChangedEventArgs` object and returns the value of `SelectedItemChangedEventArgs.SelectedItem` property from it | [`ItemSelectedEventArgsConverter`](https://docs.microsoft.com/xamarin/community-toolkit/converters/itemselectedeventargsconverter?WT.mc_id=mobile-43581-bramin) |
| ItemTappedEventArgsConverter | Converts/Extracts the incoming value from `ItemTappedEventArgs` object and returns the value of `ItemTappedEventArgs.Item` property from it | [`ItemTappedEventArgsConverter`](https://docs.microsoft.com/xamarin/community-toolkit/converters/itemtappedeventargsconverter?WT.mc_id=mobile-43581-bramin) |
| ListIsNotNullOrEmptyConverter | Converts the incoming value to a `bool` indicating whether or not the value is not null and not empty | [`ListIsNotNullOrEmptyConverter`](https://docs.microsoft.com/xamarin/community-toolkit/converters/listisnotnulloremptyconverter?WT.mc_id=mobile-43581-bramin) |
| ListIsNullOrEmptyConverter | Converts the incoming value to a `bool` indicating whether or not the value is null or empty | [`ListIsNullOrEmptyConverter`](https://docs.microsoft.com/xamarin/community-toolkit/converters/listisnulloremptyconverter?WT.mc_id=mobile-43581-bramin) |
| ListToStringConverter | Concatenates the members of a collection, using the specified separator between each member | [`ListToStringConverter`](https://docs.microsoft.com/xamarin/community-toolkit/converters/listtostringconverter?WT.mc_id=mobile-43581-bramin) |
| MathExpressionConverter | A converter that allows users to calculate an expression at runtime from supplied arguments | [`MathExpressionConverter`](https://docs.microsoft.com/xamarin/community-toolkit/converters/mathexpressionconverter) |
| MultiConverter | Converts an incoming value using all of the incoming converters in sequence | [`MultiConverter`](https://docs.microsoft.com/xamarin/community-toolkit/converters/multiconverter?WT.mc_id=mobile-43581-bramin) |
| NotEqualConverter | Checks whether the incoming value doesn't equal the provided parameter | [`NotEqualConverter`](https://docs.microsoft.com/xamarin/community-toolkit/converters/notequalconverter?WT.mc_id=mobile-43581-bramin) |
| StateToBooleanConverter | This converter can be used with `StateLayout` to determine if a certain state is visible | TBD |
| StringToListConverter | | [`StringToListConverter`](https://docs.microsoft.com/xamarin/community-toolkit/converters/stringtolistconverter?WT.mc_id=mobile-43581-bramin) |
| TextCaseConverter | Converts `string` and `char` to certain case as specified with `Type` or the parameter of the Convert method |  TBD | TimeSpanToDoubleConverter | Converts a `TimeSpan` to a `double` value expressed in seconds | TBD |
| VariableMultiValueConverter | Allows users to convert multiple `bool` value bindings to a single `bool` | TBD |

### Effects

| Feature | Description | Documentation |
| ------- | ----------- | ------------- |
| IconTintColorEffect | Tints a `VisualElement` to a specific `Color` | TBD |
| LifeCycleEffect | An effect to subscribe to the View's lifecycle events | [`LifeCycleEffect`](https://docs.microsoft.com/xamarin/community-toolkit/effects/lifecycleeffect?WT.mc_id=mobile-43581-bramin) |
| RemoveBorderEffect | Removes a border from a `VisualElement` | TBD |
| SafeAreaEffect | Indicates whether or not that element should take current safe areas into account | [`SafeAreaEffect`](https://docs.microsoft.com/xamarin/community-toolkit/effects/safeareaeffect?WT.mc_id=mobile-43581-bramin) |
| SelectAllTextEffect | Highlights all text when an `InputView` is selected | TBD |
| SemanticEffect | Provides descriptive text for screen readers to any `VisualElement` | TBD |
| ShadowEffect | Add a shadow to any `VisualElement` | TBD |
| StatusBarEffect | Set the color and style of the status bar | TBD | 
| TouchEffect | Adds additional touch events to any `VisualElement` | TBD |
| VisualFeedbackEffect | Adds color to a `VisualElement` when touched | TBD |

### Extensions

| Feature | Description | Documentation |
| ------- | ----------- | ------------- |
| ColorTo | Animation to change the `Color` of a `VisualElement` | TBD |
| ColorExtensions | Extension methods for `Color`, e.g. `ToRgbString`, ToCmykString` | TBD |
| ImageResourceExtension | Provides ImageSource by Resource Id from the current app's assembly | [`ImageResourceExtension`](https://docs.microsoft.com/xamarin/community-toolkit/extensions/imageresourceextension?WT.mc_id=mobile-43581-bramin) |
| TranslateExtension | Allows users to handle multi-language support at runtime | [`TranslateExtension`](https://docs.microsoft.com/xamarin/community-toolkit/extensions/translateextension?WT.mc_id=mobile-43581-bramin) |

### Helpers

| Feature | Description | Documentation |
| ------- | ----------- | ------------- |
| DelegateWeakEventManager | Weak Delegate event manager that allows for garbage collection when the EventHandler is still subscribed | [`DelegateWeakEventManager `](https://docs.microsoft.com/xamarin/community-toolkit/helpers/delegateweakeventmanager?WT.mc_id=mobile-43581-bramin) |
| LocalizationResourceManager | Enables users to respond to culture changes at runtime | [`LocalizationResourceManager `](https://docs.microsoft.com/en-us/xamarin/community-toolkit/helpers/localizationresourcemanager?WT.mc_id=mobile-43581-bramin) |
| WeakEventManager<T> | Weak event manager that allows for garbage collection when the EventHandler is still subscribed | [`WeakEventManager`](https://docs.microsoft.com/xamarin/community-toolkit/helpers/weakeventmanagert?WT.mc_id=mobile-43581-bramin) |

### Object Model

| Feature | Description | Documentation |
| ------- | ----------- | ------------- |
| AsyncCommand | An implementation of `IAsyncCommand`. Allows Commands to safely be used asynchronously with `Task`. | [`AsyncCommand`](https://docs.microsoft.com/xamarin/community-toolkit/objectmodel/asynccommand?WT.mc_id=mobile-43581-bramin) |
| AsyncValueCommand | An implementation of `IAsyncValueCommand`. Allows Commands to safely be used asynchronously with `ValueTask`. | [`AsyncValueCommand`](https://docs.microsoft.com/xamarin/community-toolkit/objectmodel/asyncvaluecommand?WT.mc_id=mobile-43581-bramin) |
| CommandFactory | | [`CommandFactory`](https://docs.microsoft.com/xamarin/community-toolkit/objectmodel/commandfactory?WT.mc_id=mobile-43581-bramin) |
| Grouping | Grouping of items by key into ObservableRange | TBD |
| ObservableObject | Observable object with INotifyPropertyChanged implemented using WeakEventManager | TBD |
| ObservableRangeCollection | Represents a dynamic data collection that provides notifications when items get added, removed, or when the whole list is refreshed | TBD |

### Platform Configuration

| Feature | Description | Documentation |
| ------- | ----------- | ------------- |
| PopUp Arrow Direction | iOS-specific implementation allowing the user to configure the Popup Arrow Direction | TBD |
| Popup Border Color | Windows-specific implementation allowing the user to configure the Popup Border Color | TBD |
| Navigation Bar Effect | Android-specific implementation allowing the user to customize the Navigation Bar | TBD |

### Views

| Feature | Description | Documentation |
| ------- | ----------- | ------------- |
| AvatarView | Allows the user to display an avatar or the user's initials if no avatar is available | [`AvatarView`](https://docs.microsoft.com/xamarin/community-toolkit/views/avatarview?WT.mc_id=mobile-43581-bramin) |
| BadgeView | Allows the user to show a badge with a string value on top of any control  | [`BadgeView`](https://docs.microsoft.com/xamarin/community-toolkit/views/badgeview?WT.mc_id=mobile-43581-bramin) |
| CameraView | Enables the user to display a preview of the camera output | [`CameraView`](https://docs.microsoft.com/xamarin/community-toolkit/views/cameraview?WT.mc_id=mobile-43581-bramin) |
| DockLayout | Makes it easy to dock content in all four directions (top, bottom, left and right) | [`DockLayout`](https://docs.microsoft.com/xamarin/community-toolkit/views/docklayout?WT.mc_id=mobile-43581-bramin) |
| DrawingView | Allows you to draw one or multiple lines on a canvas | TBD |
| Expander | Provides an expandable container to host any content | [`Expander`](https://docs.microsoft.com/xamarin/community-toolkit/views/expander?WT.mc_id=mobile-43581-bramin) |
| GravatarImageSource | Allows the use of Gravatar Images | TBD |
| HexLayout | A `Layout` that arranges the elements in a honeycomb pattern | TBD |
| LazyView | Allows you to delay the initialization of a `View` | [`LazyView`](https://docs.microsoft.com/xamarin/community-toolkit/views/lazyview?WT.mc_id=mobile-43581-bramin) |
| MediaElement | A view for playing video and audio | [`MediaElement`](https://docs.microsoft.com/xamarin/community-toolkit/views/mediaelement?WT.mc_id=mobile-43581-bramin) |
| Popup | A customizable popup | TBD |
| RangeSlider | Enables the user to select a range of values through a slider bar interface | [`RangeSlider`]( https://docs.microsoft.com/en-us/xamarin/community-toolkit/views/rangeslider?WT.mc_id=mobile-43581-bramin) |
| SemanticOrderView | Accessibility augmentation to set the order of `VisualElements` for screen readers   | TBD |
| SideMenuView | Adds a swipe-able side menu | TBD |
| Snackbar | Adds a snackbar | TBD |
| Shield | A type of badge that has two colored sections that contain text | [`Shield`](https://docs.microsoft.com/xamarin/community-toolkit/views/shield?WT.mc_id=mobile-43581-bramin) |
| StateLayout | Enables the user to turn any layout element like a `Grid` or `StackLayout` into an individual state-aware element  | [`StateLayout`](https://docs.microsoft.com/xamarin/community-toolkit/views/statelayout?WT.mc_id=mobile-43581-bramin) |
| TabView | Allows the user to display a set of tabs and their content | [`TabView `]( https://docs.microsoft.com/xamarin/community-toolkit/views/tabview?WT.mc_id=mobile-43581-bramin) |
| UniformGrid | A `Grid` with all rows and columns have the same size | [`UniformGrid`](https://docs.microsoft.com/xamarin/community-toolkit/views/uniformgrid?WT.mc_id=mobile-43581-bramin) |
| ViewSwitcher | Allows transitions between `VisualElement` | TBD | 

## Xamarin Community Toolkit Markup Features



