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
		File Offset 0x00C71F10
		Ram Offset 0x180c73110
		Virtual Method Slot: 65535

	Method: add_SuggestionChanged:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040B7D10
		Ram Offset 0x1840b8f10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Action
			Default Value: 
	Method: remove_SuggestionChanged:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040B7F50
		Ram Offset 0x1840b9150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Action
			Default Value: 
	Method: add_TextChanged:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040B7DB0
		Ram Offset 0x1840b8fb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Action`1<Engine.Console.GameEngineImplementation.CaretAction>
			Default Value: 
	Method: remove_TextChanged:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040B7FF0
		Ram Offset 0x1840b91f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Action`1<Engine.Console.GameEngineImplementation.CaretAction>
			Default Value: 
	Method: add_RunCommand:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040B7C70
		Ram Offset 0x1840b8e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Action`2<System.String, System.Boolean>
			Default Value: 
	Method: remove_RunCommand:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040B7EB0
		Ram Offset 0x1840b90b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Action`2<System.String, System.Boolean>
			Default Value: 
	Method: get_CurrentSuggestion:
		Accessibility: Public
		Return Type: Engine.Console.GameEngineImplementation.MatchingSuggestion
		File Offset 0x00C71E40
		Ram Offset 0x180c73040
		Virtual Method Slot: 65535

	Method: get_ConsoleSuggestions:
		Accessibility: Public
		Return Type: System.Collections.Generic.IEnumerable`1<Engine.Console.GameEngineImplementation.MatchingSuggestion>
		File Offset 0x00C71E20
		Ram Offset 0x180c73020
		Virtual Method Slot: 65535

	Method: get_CurrentSuggestionIndex:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00C945D0
		Ram Offset 0x180c957d0
		Virtual Method Slot: 65535

	Method: get_SuggestionBoxActive:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x040B7E50
		Ram Offset 0x1840b9050
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040B7B80
		Ram Offset 0x1840b8d80
		Virtual Method Slot: 65535

	Method: LoadHistory:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x040B70B0
		Ram Offset 0x1840b82b0
		Virtual Method Slot: 65535

	Method: SaveHistory:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x040B72A0
		Ram Offset 0x1840b84a0
		Virtual Method Slot: 65535

	Method: EnterPressed:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040B6230
		Ram Offset 0x1840b7430
		Virtual Method Slot: 65535

	Method: GetActiveDescription:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x040B68E0
		Ram Offset 0x1840b7ae0
		Virtual Method Slot: 65535

	Method: SetWrittenText:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040B75B0
		Ram Offset 0x1840b87b0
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
		File Offset 0x040B6B70
		Ram Offset 0x1840b7d70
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
		File Offset 0x040B67D0
		Ram Offset 0x1840b79d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: commandString
			Type: System.String
			Default Value: 
	Method: ConsoleOpened:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040B61F0
		Ram Offset 0x1840b73f0
		Virtual Method Slot: 65535

	Method: SetSuggestionIndex:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040B7500
		Ram Offset 0x1840b8700
		Virtual Method Slot: 65535

		Parameter 0:
			Name: suggestionIndex
			Type: System.Int32
			Default Value: 
	Method: FindLongestCommonSuggestion:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x040B6380
		Ram Offset 0x1840b7580
		Virtual Method Slot: 65535

	Method: WrapSuggestionIndex:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x040B7AC0
		Ram Offset 0x1840b8cc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: suggestionIndex
			Type: System.Int32
			Default Value: 
	Method: TryMoveTypeCommandPosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040B79B0
		Ram Offset 0x1840b8bb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: delta
			Type: System.Int32
			Default Value: 
	Method: RemoveActiveSuggestions:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040B7270
		Ram Offset 0x1840b8470
		Virtual Method Slot: 65535

	Method: BackspacePressed:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040B6150
		Ram Offset 0x1840b7350
		Virtual Method Slot: 65535

	Method: AutoComplete:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040B5EB0
		Ram Offset 0x1840b70b0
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
		File Offset 0x040B5E30
		Ram Offset 0x1840b7030
		Virtual Method Slot: 65535

		Parameter 0:
			Name: modificationsWereMade
			Type: System.Boolean
			Default Value: 
	Method: AutofillLongestCommonDenominator:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040B6040
		Ram Offset 0x1840b7240
		Virtual Method Slot: 65535

		Parameter 0:
			Name: modificationsWereMade
			Type: System.Boolean
			Default Value: 