Type: Engine.Console.ConsoleCommand:
	Base Class: 
		System.Object

	Interfaces:
		Engine.Console.IConsoleSuggestion

	Nested Types:
		Engine.Console.ConsoleCommand/GetArgumentSuggestionsDelegate
		Engine.Console.ConsoleCommand/UserTextInput
		Engine.Console.ConsoleCommand/ArgumentSuggestionHandling
		Engine.Console.ConsoleCommand/Argument

	Field: _ArgumentCount
		Type: System.Int32
		Offset in Defining Type: 0x10
		Has Default: False

	Field: Command
		Type: System.String
		Offset in Defining Type: 0x18
		Has Default: False

	Field: CommandLowerInvariant
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Field: HideInSuggestions
		Type: System.Boolean
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <Description>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x30
		Has Default: False

	Field: Arguments
		Type: System.Collections.Generic.Dictionary`2<System.Int32,Engine.Console.ConsoleCommand/Argument>
		Offset in Defining Type: 0x38
		Has Default: False

	Method: get_Description:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C71E20
		Ram Offset 0x180c73020
		Virtual Method Slot: 65535

	Method: set_Description:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C80FC0
		Ram Offset 0x180c821c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_ArgumentCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00C71E00
		Ram Offset 0x180c73000
		Virtual Method Slot: 65535

	Method: set_ArgumentCount:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x040A3CB0
		Ram Offset 0x1840a4eb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: SetArgumentInfo:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040A3610
		Ram Offset 0x1840a4810
		Virtual Method Slot: 65535

		Parameter 0:
			Name: argumentID
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: argumentName
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: argumentDescription
			Type: System.String
			Default Value: 
		Parameter 3:
			Name: autoAdjustArgumentCase
			Type: System.Boolean
			Default Value: True
		Parameter 4:
			Name: suggestionFiltering
			Type: Engine.Console.SuggestionFilter
			Default Value: 1
		Parameter 5:
			Name: suggestionSorting
			Type: Engine.Console.SuggestionSorter
			Default Value: 0
	Method: SetCustomArgumentHandling_DynamicFullyCustom:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040A3790
		Ram Offset 0x1840a4990
		Virtual Method Slot: 65535

		Parameter 0:
			Name: argumentID
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: getArgumentSuggestions
			Type: Engine.Console.ConsoleCommand/GetArgumentSuggestionsDelegate
			Default Value: 
	Method: SetCustomArgumentHandling_Dynamic:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040A3820
		Ram Offset 0x1840a4a20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: argumentID
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: getArgumentSuggestions
			Type: System.Action`1<Engine.Console.ArgumentSuggestionCollection>
			Default Value: 
	Method: SetCustomArgumentHandling_DelayedInitialization:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040A3700
		Ram Offset 0x1840a4900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: argumentID
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: getArgumentSuggestions
			Type: System.Action`1<Engine.Console.ArgumentSuggestionCollection>
			Default Value: 
	Method: AddSuggestion:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040A2CA0
		Ram Offset 0x1840a3ea0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: argumentIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: argumentSuggestion
			Type: System.String
			Default Value: 
	Method: AddSuggestion:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040A2CC0
		Ram Offset 0x1840a3ec0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: argumentIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: argumentSuggestion
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: customArgumentDescription
			Type: System.String
			Default Value: 
	Method: RemoveSuggestion:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040A33D0
		Ram Offset 0x1840a45d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: argumentSuggestion
			Type: System.String
			Default Value: 
	Method: RemoveSuggestion:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040A33E0
		Ram Offset 0x1840a45e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: argumentIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: argumentSuggestion
			Type: System.String
			Default Value: 
	Method: ClearSuggestions:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040A2F00
		Ram Offset 0x1840a4100
		Virtual Method Slot: 65535

		Parameter 0:
			Name: argumentIndex
			Type: System.Int32
			Default Value: 
	Method: GetCategoryStrings:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040A3110
		Ram Offset 0x1840a4310
		Virtual Method Slot: 65535

		Parameter 0:
			Name: category
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: command
			Type: System.String
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040A3B50
		Ram Offset 0x1840a4d50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: command
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: argumentCount
			Type: System.Int32
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040A3BC0
		Ram Offset 0x1840a4dc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: command
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: description
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: argumentCount
			Type: System.Int32
			Default Value: 
	Method: GetArgumentSuggestions:
		Accessibility: Public
		Return Type: Engine.Console.ISuggestionCollection
		File Offset 0x040A2F90
		Ram Offset 0x1840a4190
		Virtual Method Slot: 8

		Parameter 0:
			Name: fullArgumentString
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: customDefaultDescription
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: activeArgument
			Type: Engine.Console.ConsoleCommand/Argument
			Default Value: 
		Parameter 3:
			Name: argumentSuggestionOffset
			Type: System.Int32
			Default Value: 
	Method: ParseUserTextInput:
		Accessibility: Family
		Return Type: Engine.Console.ConsoleCommand/UserTextInput
		File Offset 0x040A3230
		Ram Offset 0x1840a4430
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fullArgumentString
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: trimEndSpace
			Type: System.Boolean
			Default Value: True
	Method: SplitFullArgumentString:
		Accessibility: Family
		Return Type: System.Collections.Generic.Dictionary`2<System.Int32, System.String>
		File Offset 0x040A38B0
		Ram Offset 0x1840a4ab0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fullArgumentString
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: trimEndSpace
			Type: System.Boolean
			Default Value: True
	Method: ExecuteCommand:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 9

		Parameter 0:
			Name: fullCommand
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: argumentString
			Type: System.String
			Default Value: 
	Method: Engine.Console.IConsoleSuggestion.get_SuggestionText:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x00C71E40
		Ram Offset 0x180c73040
		Virtual Method Slot: 5

	Method: Engine.Console.IConsoleSuggestion.get_SuggestionTextLowerInvariant:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x00C74570
		Ram Offset 0x180c75770
		Virtual Method Slot: 6

	Method: Engine.Console.IConsoleSuggestion.get_SuggestionDescription:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x00C71E20
		Ram Offset 0x180c73020
		Virtual Method Slot: 7

	Method: Engine.Console.IConsoleSuggestion.get_BoundCommand:
		Accessibility: Private
		Return Type: Engine.Console.ConsoleCommand
		File Offset 0x00C83980
		Ram Offset 0x180c84b80
		Virtual Method Slot: 4
