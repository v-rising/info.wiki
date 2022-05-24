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
		File Offset 0x004BFA30
		Ram Offset 0x1804c0630
		Virtual Method Slot: 65535

	Method: set_Description:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00879920
		Ram Offset 0x18087a520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_ArgumentCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x004C2320
		Ram Offset 0x1804c2f20
		Virtual Method Slot: 65535

	Method: set_ArgumentCount:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x028671F0
		Ram Offset 0x182867df0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: SetArgumentInfo:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02866B50
		Ram Offset 0x182867750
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
		File Offset 0x02866CD0
		Ram Offset 0x1828678d0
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
		File Offset 0x02866D60
		Ram Offset 0x182867960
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
		File Offset 0x02866C40
		Ram Offset 0x182867840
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
		File Offset 0x028661E0
		Ram Offset 0x182866de0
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
		File Offset 0x02866200
		Ram Offset 0x182866e00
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
		File Offset 0x02866910
		Ram Offset 0x182867510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: argumentSuggestion
			Type: System.String
			Default Value: 
	Method: RemoveSuggestion:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02866920
		Ram Offset 0x182867520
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
		File Offset 0x02866440
		Ram Offset 0x182867040
		Virtual Method Slot: 65535

		Parameter 0:
			Name: argumentIndex
			Type: System.Int32
			Default Value: 
	Method: GetCategoryStrings:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02866650
		Ram Offset 0x182867250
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
		File Offset 0x02867090
		Ram Offset 0x182867c90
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
		File Offset 0x02867100
		Ram Offset 0x182867d00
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
		File Offset 0x028664D0
		Ram Offset 0x1828670d0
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
		File Offset 0x02866770
		Ram Offset 0x182867370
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
		File Offset 0x02866DF0
		Ram Offset 0x1828679f0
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
		File Offset 0x00616DD0
		Ram Offset 0x1806179d0
		Virtual Method Slot: 5

	Method: Engine.Console.IConsoleSuggestion.get_SuggestionTextLowerInvariant:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x00792F40
		Ram Offset 0x180793b40
		Virtual Method Slot: 6

	Method: Engine.Console.IConsoleSuggestion.get_SuggestionDescription:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x004BFA30
		Ram Offset 0x1804c0630
		Virtual Method Slot: 7

	Method: Engine.Console.IConsoleSuggestion.get_BoundCommand:
		Accessibility: Private
		Return Type: Engine.Console.ConsoleCommand
		File Offset 0x00000400
		Ram Offset 0x180001000
		Virtual Method Slot: 4
