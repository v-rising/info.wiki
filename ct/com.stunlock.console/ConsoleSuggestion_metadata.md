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
		File Offset 0x040B4BC0
		Ram Offset 0x1840b5dc0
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
		File Offset 0x040B4C30
		Ram Offset 0x1840b5e30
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
		File Offset 0x040B4B90
		Ram Offset 0x1840b5d90
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: Engine.Console.ConsoleSuggestion
			Default Value: 
	Method: Engine.Console.IConsoleSuggestion.get_SuggestionText:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x00D2CE90
		Ram Offset 0x180d2e090
		Virtual Method Slot: 6

	Method: Engine.Console.IConsoleSuggestion.get_SuggestionTextLowerInvariant:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x00C71E30
		Ram Offset 0x180c73030
		Virtual Method Slot: 7

	Method: Engine.Console.IConsoleSuggestion.get_SuggestionDescription:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x00C71E40
		Ram Offset 0x180c73040
		Virtual Method Slot: 8

	Method: Engine.Console.IConsoleSuggestion.get_BoundCommand:
		Accessibility: Private
		Return Type: Engine.Console.ConsoleCommand
		File Offset 0x00D94890
		Ram Offset 0x180d95a90
		Virtual Method Slot: 5
