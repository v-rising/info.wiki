Type: Project.Shared.ValidNameChecker:
	Base Class: 
		System.Object

	Interfaces:

	Static Field: _LatinDefault
		Type: System.String
		Offset in Defining Type: 0x89230
		Has Default: True
		Default Value: a-zA-Z0-9\s'

	Static Field: _HangulSyllables
		Type: System.String
		Offset in Defining Type: 0x89256
		Has Default: True
		Default Value: 가

	Static Field: _InvalidCharacterRegexPattern
		Type: System.String
		Offset in Defining Type: 0x89280
		Has Default: False

	Static Field: MAX_SPACES_IN_PLAYER_NAMES
		Type: System.Int32
		Offset in Defining Type: 0x89313
		Has Default: True
		Default Value: 0

	Static Field: MAX_CHARACTER_NAME_LENGTH
		Type: System.Int32
		Offset in Defining Type: 0x89320
		Has Default: True
		Default Value: 20

	Static Field: LINE_BREAK_PATTERN
		Type: System.String
		Offset in Defining Type: 0x89338
		Has Default: True
		Default Value: [
	]+

	Static Field: _LatinExtended
		Type: System.String
		Offset in Defining Type: 0x7459EEC
		Has Default: True
		Default Value: À-ÖØ-öø

	Static Field: MAX_SPACES_IN_NAMES
		Type: System.Int32
		Offset in Defining Type: 0x74D6F98
		Has Default: True
		Default Value: 2

	Method: GetValidNameResult:
		Accessibility: Public
		Return Type: Project.Shared.ValidNameResult
		File Offset 0x027E53A0
		Ram Offset 0x1827e65a0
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
		File Offset 0x027E56C0
		Ram Offset 0x1827e68c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
	Method: TryStripRegexPattern:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x027E5770
		Ram Offset 0x1827e6970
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
		File Offset 0x027E5860
		Ram Offset 0x1827e6a60
		Virtual Method Slot: 65535
