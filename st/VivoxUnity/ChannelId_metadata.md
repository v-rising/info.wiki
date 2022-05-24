Type: VivoxUnity.ChannelId:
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

	Field: _environmentId
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _type
		Type: VivoxUnity.ChannelType
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _properties
		Type: VivoxUnity.Channel3DProperties
		Offset in Defining Type: 0x38
		Has Default: False

	Method: GetUriDesignator:
		Accessibility: Assembly
		Return Type: System.String
		File Offset 0x019652B0
		Ram Offset 0x181965eb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: VivoxUnity.ChannelType
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01965CB0
		Ram Offset 0x1819668b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: uri
			Type: System.String
			Default Value: 
	Method: get_Name:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00616DD0
		Ram Offset 0x1806179d0
		Virtual Method Slot: 65535

	Method: get_Type:
		Accessibility: Public
		Return Type: VivoxUnity.ChannelType
		File Offset 0x00830E00
		Ram Offset 0x180831a00
		Virtual Method Slot: 65535

	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01965080
		Ram Offset 0x181965c80
		Virtual Method Slot: 0

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
	Method: Equals:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01965000
		Ram Offset 0x181965c00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: VivoxUnity.ChannelId
			Default Value: 
	Method: GetHashCode:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x019651D0
		Ram Offset 0x181965dd0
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
			Type: VivoxUnity.ChannelId
			Default Value: 
	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x019656F0
		Ram Offset 0x1819662f0
		Virtual Method Slot: 3

	Method: IsValid:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x019654C0
		Ram Offset 0x1819660c0
		Virtual Method Slot: 65535

	Method: IsValidName:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x019653F0
		Ram Offset 0x181965ff0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 