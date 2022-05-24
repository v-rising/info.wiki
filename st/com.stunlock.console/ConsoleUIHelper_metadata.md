Type: Engine.Console.GameEngineImplementation.ConsoleUIHelper:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		Engine.Console.GameEngineImplementation.ConsoleUIHelper/<>c

	Field: _CurrentSuggestionLongestCommonDenominator
		Type: System.String
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _CurrentSuggestion
		Type: Engine.Console.GameEngineImplementation.MatchingSuggestion
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _SelectedCommand
		Type: Engine.Console.ConsoleCommand
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _SelectedArgument
		Type: Engine.Console.ConsoleCommand/Argument
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _ConsoleSuggestions
		Type: System.Collections.Generic.List`1<Engine.Console.GameEngineImplementation.MatchingSuggestion>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _ForcedDescription
		Type: System.String
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _CurrentSuggestionIndex
		Type: System.Int32
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _ShowSuggestionBox
		Type: System.Boolean
		Offset in Defining Type: 0x44
		Has Default: False

	Field: _WrittenText
		Type: System.String
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _TypeCommandPosition
		Type: System.Int32
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _TypedCommands
		Type: System.Collections.Generic.List`1<System.String>
		Offset in Defining Type: 0x58
		Has Default: False

	Field: SuggestionChanged
		Type: System.Action
		Offset in Defining Type: 0x60
		Has Default: False

	Field: TextChanged
		Type: System.Action`1<Engine.Console.GameEngineImplementation.CaretAction>
		Offset in Defining Type: 0x68
		Has Default: False

	Field: RunCommand
		Type: System.Action`2<System.String,System.Boolean>
		Offset in Defining Type: 0x70
		Has Default: False

	Method: get_WrittenText:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x007C9620
		Ram Offset 0x1807ca220
		Virtual Method Slot: 65535

	Method: add_SuggestionChanged:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0287B260
		Ram Offset 0x18287be60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Action
			Default Value: 
	Method: remove_SuggestionChanged:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0287B4A0
		Ram Offset 0x18287c0a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Action
			Default Value: 
	Method: add_TextChanged:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0287B300
		Ram Offset 0x18287bf00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Action`1<Engine.Console.GameEngineImplementation.CaretAction>
			Default Value: 
	Method: remove_TextChanged:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0287B540
		Ram Offset 0x18287c140
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Action`1<Engine.Console.GameEngineImplementation.CaretAction>
			Default Value: 
	Method: add_RunCommand:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0287B1C0
		Ram Offset 0x18287bdc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Action`2<System.String, System.Boolean>
			Default Value: 
	Method: remove_RunCommand:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0287B400
		Ram Offset 0x18287c000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Action`2<System.String, System.Boolean>
			Default Value: 
	Method: get_CurrentSuggestion:
		Accessibility: Public
		Return Type: Engine.Console.GameEngineImplementation.MatchingSuggestion
		File Offset 0x00616DD0
		Ram Offset 0x1806179d0
		Virtual Method Slot: 65535

	Method: get_ConsoleSuggestions:
		Accessibility: Public
		Return Type: System.Collections.Generic.IEnumerable`1<Engine.Console.GameEngineImplementation.MatchingSuggestion>
		File Offset 0x004BFA30
		Ram Offset 0x1804c0630
		Virtual Method Slot: 65535

	Method: get_CurrentSuggestionIndex:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01A00D40
		Ram Offset 0x181a01940
		Virtual Method Slot: 65535

	Method: get_SuggestionBoxActive:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0287B3A0
		Ram Offset 0x18287bfa0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0287B0D0
		Ram Offset 0x18287bcd0
		Virtual Method Slot: 65535

	Method: LoadHistory:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0287A600
		Ram Offset 0x18287b200
		Virtual Method Slot: 65535

	Method: SaveHistory:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0287A7F0
		Ram Offset 0x18287b3f0
		Virtual Method Slot: 65535

	Method: EnterPressed:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02879780
		Ram Offset 0x18287a380
		Virtual Method Slot: 65535

	Method: GetActiveDescription:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02879E30
		Ram Offset 0x18287aa30
		Virtual Method Slot: 65535

	Method: SetWrittenText:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0287AB00
		Ram Offset 0x18287b700
		Virtual Method Slot: 65535

		Parameter 0:
			Name: text
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: reason
			Type: Engine.Console.GameEngineImplementation.CaretAction
			Default Value: 
		Parameter 2:
			Name: getSuggestion
			Type: System.Boolean
			Default Value: True
	Method: GetAutoCompletionSuggestion:
		Accessibility: Public
		Return Type: Engine.Console.ISuggestionCollection
		File Offset 0x0287A0C0
		Ram Offset 0x18287acc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: text
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: selectedCommand
			Type: Engine.Console.ConsoleCommand
			Default Value: 
		Parameter 2:
			Name: activeArgument
			Type: Engine.Console.ConsoleCommand/Argument
			Default Value: 
		Parameter 3:
			Name: suggestionOffset
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: forcedDescription
			Type: System.String
			Default Value: 
	Method: FindPerfectMatchingCommand:
		Accessibility: Private
		Return Type: Engine.Console.ConsoleCommand
		File Offset 0x02879D20
		Ram Offset 0x18287a920
		Virtual Method Slot: 65535

		Parameter 0:
			Name: commandString
			Type: System.String
			Default Value: 
	Method: ConsoleOpened:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02879740
		Ram Offset 0x18287a340
		Virtual Method Slot: 65535

	Method: SetSuggestionIndex:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0287AA50
		Ram Offset 0x18287b650
		Virtual Method Slot: 65535

		Parameter 0:
			Name: suggestionIndex
			Type: System.Int32
			Default Value: 
	Method: FindLongestCommonSuggestion:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x028798D0
		Ram Offset 0x18287a4d0
		Virtual Method Slot: 65535

	Method: WrapSuggestionIndex:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0287B010
		Ram Offset 0x18287bc10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: suggestionIndex
			Type: System.Int32
			Default Value: 
	Method: TryMoveTypeCommandPosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0287AF00
		Ram Offset 0x18287bb00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: delta
			Type: System.Int32
			Default Value: 
	Method: RemoveActiveSuggestions:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0287A7C0
		Ram Offset 0x18287b3c0
		Virtual Method Slot: 65535

	Method: BackspacePressed:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028796A0
		Ram Offset 0x18287a2a0
		Virtual Method Slot: 65535

	Method: AutoComplete:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02879400
		Ram Offset 0x18287a000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: autoComplete
			Type: Engine.Console.GameEngineImplementation.AutoCompleteType
			Default Value: 
		Parameter 1:
			Name: modificationsWereMade
			Type: System.Boolean
			Default Value: 
	Method: AutoCompleteFullWord:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02879380
		Ram Offset 0x182879f80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: modificationsWereMade
			Type: System.Boolean
			Default Value: 
	Method: AutofillLongestCommonDenominator:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02879590
		Ram Offset 0x18287a190
		Virtual Method Slot: 65535

		Parameter 0:
			Name: modificationsWereMade
			Type: System.Boolean
			Default Value: 