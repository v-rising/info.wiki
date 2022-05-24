Type: Engine.Console.ArgumentSuggestionCollection:
	Base Class: 
		System.Object

	Interfaces:
		Engine.Console.ISuggestionCollection

	Field: _Collection
		Type: Engine.Console.SuggestionCollection
		Offset in Defining Type: 0x10
		Has Default: False

	Field: <BoundCommand>k__BackingField
		Type: Engine.Console.ConsoleCommand
		Offset in Defining Type: 0x18
		Has Default: False

	Method: get_Suggestions:
		Accessibility: Public
		Return Type: System.Collections.Generic.IEnumerable`1<Engine.Console.IConsoleSuggestion>
		File Offset 0x040A0D90
		Ram Offset 0x1840a1f90
		Virtual Method Slot: 4

	Method: get_BoundCommand:
		Accessibility: Public
		Return Type: Engine.Console.ConsoleCommand
		File Offset 0x00C71E40
		Ram Offset 0x180c73040
		Virtual Method Slot: 65535

	Method: set_BoundCommand:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C751B0
		Ram Offset 0x180c763b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Engine.Console.ConsoleCommand
			Default Value: 
	Method: Create:
		Accessibility: Public
		Return Type: Engine.Console.ArgumentSuggestionCollection
		File Offset 0x040A0CE0
		Ram Offset 0x1840a1ee0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: boundCommand
			Type: Engine.Console.ConsoleCommand
			Default Value: 
	Method: CreateWithFilter:
		Accessibility: Public
		Return Type: Engine.Console.ArgumentSuggestionCollection
		File Offset 0x040A0C40
		Ram Offset 0x1840a1e40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: boundCommand
			Type: Engine.Console.ConsoleCommand
			Default Value: 
		Parameter 1:
			Name: filterString
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: filterType
			Type: Engine.Console.SuggestionFilter
			Default Value: 1
		Parameter 3:
			Name: sortType
			Type: Engine.Console.SuggestionSorter
			Default Value: 0
	Method: .ctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F16790
		Ram Offset 0x180f17990
		Virtual Method Slot: 65535

		Parameter 0:
			Name: boundCommand
			Type: Engine.Console.ConsoleCommand
			Default Value: 
		Parameter 1:
			Name: collection
			Type: Engine.Console.SuggestionCollection
			Default Value: 
	Method: AddSuggestion:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040A0AC0
		Ram Offset 0x1840a1cc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: suggestion
			Type: System.String
			Default Value: 
	Method: AddSuggestion:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040A0A80
		Ram Offset 0x1840a1c80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: suggestion
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: customDescription
			Type: System.String
			Default Value: 
	Method: AddSuggestion:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040A0BB0
		Ram Offset 0x1840a1db0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: suggestion
			Type: Engine.Console.IConsoleSuggestion
			Default Value: 
	Method: AddSuggestions:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040A0BF0
		Ram Offset 0x1840a1df0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: suggestions
			Type: System.Collections.Generic.IEnumerable`1<System.String>
			Default Value: 
	Method: AddSuggestions:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040A0BD0
		Ram Offset 0x1840a1dd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: suggestions
			Type: System.Collections.Generic.IEnumerable`1<Engine.Console.IConsoleSuggestion>
			Default Value: 
	Method: RemoveSuggestion:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040A0D70
		Ram Offset 0x1840a1f70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: suggestion
			Type: System.String
			Default Value: 
	Method: ClearSuggestions:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040A0C20
		Ram Offset 0x1840a1e20
		Virtual Method Slot: 65535
