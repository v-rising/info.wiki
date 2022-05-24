Type: Engine.Console.SuggestionCollection:
	Base Class: 
		System.Object

	Interfaces:
		Engine.Console.ISuggestionCollection

	Field: _Suggestions
		Type: System.Collections.Generic.IDictionary`2<System.String,Engine.Console.IConsoleSuggestion>
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _AddOrderTracker
		Type: System.Collections.Generic.Dictionary`2<System.String,System.Int32>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _SuggestionsAdded
		Type: System.Int32
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _FilterType
		Type: Engine.Console.SuggestionFilter
		Offset in Defining Type: 0x24
		Has Default: False

	Field: _SortType
		Type: Engine.Console.SuggestionSorter
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _FilterString
		Type: System.String
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _FilterStringLower
		Type: System.String
		Offset in Defining Type: 0x38
		Has Default: False

	Method: get_Suggestions:
		Accessibility: Public
		Return Type: System.Collections.Generic.IEnumerable`1<Engine.Console.IConsoleSuggestion>
		File Offset 0x056D0510
		Ram Offset 0x1856d1710
		Virtual Method Slot: 4

	Method: get_Count:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x056D0460
		Ram Offset 0x1856d1660
		Virtual Method Slot: 65535

	Method: Create:
		Accessibility: Public
		Return Type: Engine.Console.SuggestionCollection
		File Offset 0x056CFFF0
		Ram Offset 0x1856d11f0
		Virtual Method Slot: 65535

	Method: CreateWithFilter:
		Accessibility: Public
		Return Type: Engine.Console.SuggestionCollection
		File Offset 0x056CFF70
		Ram Offset 0x1856d1170
		Virtual Method Slot: 65535

		Parameter 0:
			Name: filterString
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: filterType
			Type: Engine.Console.SuggestionFilter
			Default Value: 1
		Parameter 2:
			Name: sortType
			Type: Engine.Console.SuggestionSorter
			Default Value: 0
	Method: .ctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x056D0230
		Ram Offset 0x1856d1430
		Virtual Method Slot: 65535

		Parameter 0:
			Name: filterString
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: filterType
			Type: Engine.Console.SuggestionFilter
			Default Value: 1
		Parameter 2:
			Name: sortType
			Type: Engine.Console.SuggestionSorter
			Default Value: 0
	Method: AddSuggestion:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x056CF790
		Ram Offset 0x1856d0990
		Virtual Method Slot: 65535

		Parameter 0:
			Name: suggestion
			Type: Engine.Console.IConsoleSuggestion
			Default Value: 
	Method: AddSuggestion:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x056CF990
		Ram Offset 0x1856d0b90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: boundCommand
			Type: Engine.Console.ConsoleCommand
			Default Value: 
		Parameter 1:
			Name: suggestion
			Type: System.String
			Default Value: 
	Method: AddSuggestion:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x056CFA30
		Ram Offset 0x1856d0c30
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
	Method: AddSuggestions:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x056CFD00
		Ram Offset 0x1856d0f00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: suggestions
			Type: System.Collections.Generic.IEnumerable`1<Engine.Console.IConsoleSuggestion>
			Default Value: 
	Method: AddSuggestions:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x056CFAF0
		Ram Offset 0x1856d0cf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: boundCommand
			Type: Engine.Console.ConsoleCommand
			Default Value: 
		Parameter 1:
			Name: suggestions
			Type: System.Collections.Generic.IEnumerable`1<System.String>
			Default Value: 
	Method: Contains:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x056CFF00
		Ram Offset 0x1856d1100
		Virtual Method Slot: 65535

		Parameter 0:
			Name: suggestion
			Type: System.String
			Default Value: 
	Method: RemoveSuggestion:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x056D0050
		Ram Offset 0x1856d1250
		Virtual Method Slot: 65535

		Parameter 0:
			Name: suggestion
			Type: System.String
			Default Value: 
	Method: ClearSuggestions:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x056CFE90
		Ram Offset 0x1856d1090
		Virtual Method Slot: 65535

	Method: <.ctor>b__13_0:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x056D0100
		Ram Offset 0x1856d1300
		Virtual Method Slot: 65535

		Parameter 0:
			Name: s1
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: s2
			Type: System.String
			Default Value: 
	Method: <.ctor>b__13_1:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x056D0190
		Ram Offset 0x1856d1390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: s1
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: s2
			Type: System.String
			Default Value: 