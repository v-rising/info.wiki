Type: Engine.Console.ConsoleSuggestion:
	Base Class: 
		System.ValueType

	Interfaces:
		System.IComparable`1<Engine.Console.ConsoleSuggestion>
		Engine.Console.IConsoleSuggestion

	Field: BoundCommand
		Type: Engine.Console.ConsoleCommand
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Suggestion
		Type: System.String
		Offset in Defining Type: 0x8
		Has Default: False

	Field: SuggestionLowerInvariant
		Type: System.String
		Offset in Defining Type: 0x10
		Has Default: False

	Field: CustomDescription
		Type: System.String
		Offset in Defining Type: 0x18
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02878100
		Ram Offset 0x182878d00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: boundCommand
			Type: Engine.Console.ConsoleCommand
			Default Value: 
		Parameter 1:
			Name: suggestion
			Type: System.String
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02878170
		Ram Offset 0x182878d70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: boundCommand
			Type: Engine.Console.ConsoleCommand
			Default Value: 
		Parameter 1:
			Name: suggestion
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: customDescription
			Type: System.String
			Default Value: 
	Method: CompareTo:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x028780D0
		Ram Offset 0x182878cd0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: Engine.Console.ConsoleSuggestion
			Default Value: 
	Method: Engine.Console.IConsoleSuggestion.get_SuggestionText:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x00DB49C0
		Ram Offset 0x180db55c0
		Virtual Method Slot: 6

	Method: Engine.Console.IConsoleSuggestion.get_SuggestionTextLowerInvariant:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x0060E810
		Ram Offset 0x18060f410
		Virtual Method Slot: 7

	Method: Engine.Console.IConsoleSuggestion.get_SuggestionDescription:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x00616DD0
		Ram Offset 0x1806179d0
		Virtual Method Slot: 8

	Method: Engine.Console.IConsoleSuggestion.get_BoundCommand:
		Accessibility: Private
		Return Type: Engine.Console.ConsoleCommand
		File Offset 0x00704680
		Ram Offset 0x180705280
		Virtual Method Slot: 5
