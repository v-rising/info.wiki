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
		File Offset 0x02864290
		Ram Offset 0x182864e90
		Virtual Method Slot: 4

	Method: get_BoundCommand:
		Accessibility: Public
		Return Type: Engine.Console.ConsoleCommand
		File Offset 0x00616DD0
		Ram Offset 0x1806179d0
		Virtual Method Slot: 65535

	Method: set_BoundCommand:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00879290
		Ram Offset 0x180879e90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Engine.Console.ConsoleCommand
			Default Value: 
	Method: Create:
		Accessibility: Public
		Return Type: Engine.Console.ArgumentSuggestionCollection
		File Offset 0x028641E0
		Ram Offset 0x182864de0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: boundCommand
			Type: Engine.Console.ConsoleCommand
			Default Value: 
	Method: CreateWithFilter:
		Accessibility: Public
		Return Type: Engine.Console.ArgumentSuggestionCollection
		File Offset 0x02864140
		Ram Offset 0x182864d40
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
		File Offset 0x0268BC50
		Ram Offset 0x18268c850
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
		File Offset 0x02863FC0
		Ram Offset 0x182864bc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: suggestion
			Type: System.String
			Default Value: 
	Method: AddSuggestion:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02863F80
		Ram Offset 0x182864b80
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
		File Offset 0x028640B0
		Ram Offset 0x182864cb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: suggestion
			Type: Engine.Console.IConsoleSuggestion
			Default Value: 
	Method: AddSuggestions:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028640F0
		Ram Offset 0x182864cf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: suggestions
			Type: System.Collections.Generic.IEnumerable`1<System.String>
			Default Value: 
	Method: AddSuggestions:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028640D0
		Ram Offset 0x182864cd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: suggestions
			Type: System.Collections.Generic.IEnumerable`1<Engine.Console.IConsoleSuggestion>
			Default Value: 
	Method: RemoveSuggestion:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02864270
		Ram Offset 0x182864e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: suggestion
			Type: System.String
			Default Value: 
	Method: ClearSuggestions:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02864120
		Ram Offset 0x182864d20
		Virtual Method Slot: 65535
