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
		File Offset 0x03DE9E20
		Ram Offset 0x183deaa20
		Virtual Method Slot: 4

	Method: get_Count:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03DE9D70
		Ram Offset 0x183dea970
		Virtual Method Slot: 65535

	Method: Create:
		Accessibility: Public
		Return Type: Engine.Console.SuggestionCollection
		File Offset 0x03DE9900
		Ram Offset 0x183dea500
		Virtual Method Slot: 65535

	Method: CreateWithFilter:
		Accessibility: Public
		Return Type: Engine.Console.SuggestionCollection
		File Offset 0x03DE9880
		Ram Offset 0x183dea480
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
		File Offset 0x03DE9B40
		Ram Offset 0x183dea740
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
		File Offset 0x03DE90A0
		Ram Offset 0x183de9ca0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: suggestion
			Type: Engine.Console.IConsoleSuggestion
			Default Value: 
	Method: AddSuggestion:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03DE92A0
		Ram Offset 0x183de9ea0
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
		File Offset 0x03DE9340
		Ram Offset 0x183de9f40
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
		File Offset 0x03DE9610
		Ram Offset 0x183dea210
		Virtual Method Slot: 65535

		Parameter 0:
			Name: suggestions
			Type: System.Collections.Generic.IEnumerable`1<Engine.Console.IConsoleSuggestion>
			Default Value: 
	Method: AddSuggestions:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03DE9400
		Ram Offset 0x183dea000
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
		File Offset 0x03DE9810
		Ram Offset 0x183dea410
		Virtual Method Slot: 65535

		Parameter 0:
			Name: suggestion
			Type: System.String
			Default Value: 
	Method: RemoveSuggestion:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03DE9960
		Ram Offset 0x183dea560
		Virtual Method Slot: 65535

		Parameter 0:
			Name: suggestion
			Type: System.String
			Default Value: 
	Method: ClearSuggestions:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03DE97A0
		Ram Offset 0x183dea3a0
		Virtual Method Slot: 65535

	Method: <.ctor>b__13_0:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x03DE9A10
		Ram Offset 0x183dea610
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
		File Offset 0x03DE9AA0
		Ram Offset 0x183dea6a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: s1
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: s2
			Type: System.String
			Default Value: 