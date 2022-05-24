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
		File Offset 0x03DE5250
		Ram Offset 0x183de5e50
		Virtual Method Slot: 4

	Method: get_SuggestionText:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03DE53A0
		Ram Offset 0x183de5fa0
		Virtual Method Slot: 5

	Method: get_SuggestionTextLowerInvariant:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03DE5350
		Ram Offset 0x183de5f50
		Virtual Method Slot: 6

	Method: get_SuggestionDescription:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03DE5300
		Ram Offset 0x183de5f00
		Virtual Method Slot: 7

	Method: get_SuggestionStartOffset:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00BD09C0
		Ram Offset 0x180bd15c0
		Virtual Method Slot: 65535

	Method: get_ExtraSuggestionText:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00616DD0
		Ram Offset 0x1806179d0
		Virtual Method Slot: 65535

	Method: get_SuggestionStartMatches:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01123CF0
		Ram Offset 0x1811248f0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03DE5130
		Ram Offset 0x183de5d30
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
		File Offset 0x03DE4D10
		Ram Offset 0x183de5910
		Virtual Method Slot: 65535

	Method: GetBaseTextAfterSuggestionStart:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03DE4CE0
		Ram Offset 0x183de58e0
		Virtual Method Slot: 65535

	Method: GetMergedBaseTextAndSuggestion:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03DE4D40
		Ram Offset 0x183de5940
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