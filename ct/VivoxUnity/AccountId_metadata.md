Type: VivoxUnity.AccountId:
	Base Class: 
		System.Object

	Interfaces:

	Field: _domain
		Type: System.String
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _name
		Type: System.String
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _issuer
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _displayname
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _environmentId
		Type: System.String
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _spokenLanguages
		Type: System.String[]
		Offset in Defining Type: 0x38
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03481CB0
		Ram Offset 0x183482eb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: uri
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: displayname
			Type: System.String
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03481510
		Ram Offset 0x183482710
		Virtual Method Slot: 65535

		Parameter 0:
			Name: issuer
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: domain
			Type: System.String
			Default Value: 
		Parameter 3:
			Name: displayname
			Type: System.String
			Default Value: 
		Parameter 4:
			Name: spokenLanguages
			Type: System.String[]
			Default Value: 
		Parameter 5:
			Name: environmentId
			Type: System.String
			Default Value: 
	Method: get_Name:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C71E40
		Ram Offset 0x180c73040
		Virtual Method Slot: 65535

	Method: get_SpokenLanguages:
		Accessibility: Public
		Return Type: System.String[]
		File Offset 0x03482B70
		Ram Offset 0x183483d70
		Virtual Method Slot: 65535

	Method: get_AccountName:
		Accessibility: Assembly
		Return Type: System.String
		File Offset 0x034825A0
		Ram Offset 0x1834837a0
		Virtual Method Slot: 65535

	Method: get_DisplayName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03482B00
		Ram Offset 0x183483d00
		Virtual Method Slot: 65535

	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03480B70
		Ram Offset 0x183481d70
		Virtual Method Slot: 0

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
	Method: Equals:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x03480CB0
		Ram Offset 0x183481eb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: VivoxUnity.AccountId
			Default Value: 
	Method: GetHashCode:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03480D20
		Ram Offset 0x183481f20
		Virtual Method Slot: 2

	Method: get_IsEmpty:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03482B30
		Ram Offset 0x183483d30
		Virtual Method Slot: 65535

	Method: IsNullOrEmpty:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03480DC0
		Ram Offset 0x183481fc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: VivoxUnity.AccountId
			Default Value: 
	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03480EE0
		Ram Offset 0x1834820e0
		Virtual Method Slot: 3

	Method: IsValidName:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x03480E10
		Ram Offset 0x183482010
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 