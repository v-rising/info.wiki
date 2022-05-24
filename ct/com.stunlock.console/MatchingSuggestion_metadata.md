Type: Engine.Console.GameEngineImplementation.MatchingSuggestion:
	Base Class: 
		System.Object

	Interfaces:
		Engine.Console.IConsoleSuggestion

	Field: Suggestion
		Type: Engine.Console.IConsoleSuggestion
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _ExtraSuggestionText
		Type: System.String
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _BaseText
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _BaseTextSuggestionStartOffset
		Type: System.Int32
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _SuggestionStartMatches
		Type: System.Boolean
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: FullSuggestionText
		Type: System.String
		Offset in Defining Type: 0x30
		Has Default: False

	Method: get_BoundCommand:
		Accessibility: Public
		Return Type: Engine.Console.ConsoleCommand
		File Offset 0x056CB940
		Ram Offset 0x1856ccb40
		Virtual Method Slot: 4

	Method: get_SuggestionText:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x056CBA90
		Ram Offset 0x1856ccc90
		Virtual Method Slot: 5

	Method: get_SuggestionTextLowerInvariant:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x056CBA40
		Ram Offset 0x1856ccc40
		Virtual Method Slot: 6

	Method: get_SuggestionDescription:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x056CB9F0
		Ram Offset 0x1856ccbf0
		Virtual Method Slot: 7

	Method: get_SuggestionStartOffset:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00C76B10
		Ram Offset 0x180c77d10
		Virtual Method Slot: 65535

	Method: get_ExtraSuggestionText:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C71E40
		Ram Offset 0x180c73040
		Virtual Method Slot: 65535

	Method: get_SuggestionStartMatches:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00D3A130
		Ram Offset 0x180d3b330
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x056CB820
		Ram Offset 0x1856cca20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: baseText
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: baseTextSuggestionStartOffset
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: suggestion
			Type: Engine.Console.IConsoleSuggestion
			Default Value: 
	Method: GetBaseTextUntilSuggestionStart:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x056CB400
		Ram Offset 0x1856cc600
		Virtual Method Slot: 65535

	Method: GetBaseTextAfterSuggestionStart:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x056CB3D0
		Ram Offset 0x1856cc5d0
		Virtual Method Slot: 65535

	Method: GetMergedBaseTextAndSuggestion:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x056CB430
		Ram Offset 0x1856cc630
		Virtual Method Slot: 65535

		Parameter 0:
			Name: includeSuggestionStartOffset
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: encloseSuggestionStart
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: encloseSuggestionEnd
			Type: System.String
			Default Value: 