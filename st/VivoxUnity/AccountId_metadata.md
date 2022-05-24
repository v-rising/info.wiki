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
		File Offset 0x01960870
		Ram Offset 0x181961470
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
		File Offset 0x019600D0
		Ram Offset 0x181960cd0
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
		File Offset 0x00616DD0
		Ram Offset 0x1806179d0
		Virtual Method Slot: 65535

	Method: get_SpokenLanguages:
		Accessibility: Public
		Return Type: System.String[]
		File Offset 0x01961730
		Ram Offset 0x181962330
		Virtual Method Slot: 65535

	Method: get_AccountName:
		Accessibility: Assembly
		Return Type: System.String
		File Offset 0x01961160
		Ram Offset 0x181961d60
		Virtual Method Slot: 65535

	Method: get_DisplayName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x019616C0
		Ram Offset 0x1819622c0
		Virtual Method Slot: 65535

	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0195F730
		Ram Offset 0x181960330
		Virtual Method Slot: 0

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
	Method: Equals:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0195F870
		Ram Offset 0x181960470
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: VivoxUnity.AccountId
			Default Value: 
	Method: GetHashCode:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0195F8E0
		Ram Offset 0x1819604e0
		Virtual Method Slot: 2

	Method: get_IsEmpty:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x019616F0
		Ram Offset 0x1819622f0
		Virtual Method Slot: 65535

	Method: IsNullOrEmpty:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0195F980
		Ram Offset 0x181960580
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: VivoxUnity.AccountId
			Default Value: 
	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0195FAA0
		Ram Offset 0x1819606a0
		Virtual Method Slot: 3

	Method: IsValidName:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x0195F9D0
		Ram Offset 0x1819605d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 