Type: Project.Shared.ValidNameChecker:
	Base Class: 
		System.Object

	Interfaces:

	Static Field: _LatinDefault
		Type: System.String
		Offset in Defining Type: 0x329A8
		Has Default: True
		Default Value: a-zA-Z0-9\s'

	Static Field: _LatinExtended
		Type: System.String
		Offset in Defining Type: 0x329A8
		Has Default: True
		Default Value: À-ÖØ-öø

	Static Field: _InvalidCharacterRegexPattern
		Type: System.String
		Offset in Defining Type: 0x33CE1
		Has Default: False

	Static Field: MAX_SPACES_IN_NAMES
		Type: System.Int32
		Offset in Defining Type: 0x33CE1
		Has Default: True
		Default Value: 2

	Static Field: MAX_CHARACTER_NAME_LENGTH
		Type: System.Int32
		Offset in Defining Type: 0x33CEE
		Has Default: True
		Default Value: 20

	Static Field: _HangulSyllables
		Type: System.String
		Offset in Defining Type: 0x7517B04
		Has Default: True
		Default Value: 가

	Static Field: MAX_SPACES_IN_PLAYER_NAMES
		Type: System.Int32
		Offset in Defining Type: 0x7517B14
		Has Default: True
		Default Value: 0

	Static Field: LINE_BREAK_PATTERN
		Type: System.String
		Offset in Defining Type: 0x7517B34
		Has Default: True
		Default Value: [
	]+

	Method: GetValidNameResult:
		Accessibility: Public
		Return Type: Project.Shared.ValidNameResult
		File Offset 0x00FE8BF0
		Ram Offset 0x180fe97f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: nameMode
			Type: Project.Shared.ValidNameMode
			Default Value: 0
	Method: RemoveInvalidCharacters:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00FE8F10
		Ram Offset 0x180fe9b10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
	Method: TryStripRegexPattern:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FE8FC0
		Ram Offset 0x180fe9bc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: input
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: regexPattern
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: options
			Type: System.Text.RegularExpressions.RegexOptions
			Default Value: 2
	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00FE90B0
		Ram Offset 0x180fe9cb0
		Virtual Method Slot: 65535
