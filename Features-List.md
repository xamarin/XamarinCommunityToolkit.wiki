# Features

This page documents the features for the following Toolkits:
- [`Xamarin.CommunityToolkit`](#Xamarin-community-toolkit-features)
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


## Xamarin Community Toolkit Markup Features

| Feature | Description | Documentation |
| ------- | ----------- | ------------- |
