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
		File Offset 0x034866E0
		Ram Offset 0x1834878e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: VivoxUnity.ChannelType
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x034870E0
		Ram Offset 0x1834882e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: uri
			Type: System.String
			Default Value: 
	Method: get_Name:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C71E40
		Ram Offset 0x180c73040
		Virtual Method Slot: 65535

	Method: get_Type:
		Accessibility: Public
		Return Type: VivoxUnity.ChannelType
		File Offset 0x00C76AB0
		Ram Offset 0x180c77cb0
		Virtual Method Slot: 65535

	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x034864B0
		Ram Offset 0x1834876b0
		Virtual Method Slot: 0

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
	Method: Equals:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x03486430
		Ram Offset 0x183487630
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: VivoxUnity.ChannelId
			Default Value: 
	Method: GetHashCode:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03486600
		Ram Offset 0x183487800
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
			Type: VivoxUnity.ChannelId
			Default Value: 
	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03486B20
		Ram Offset 0x183487d20
		Virtual Method Slot: 3

	Method: IsValid:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x034868F0
		Ram Offset 0x183487af0
		Virtual Method Slot: 65535

	Method: IsValidName:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x03486820
		Ram Offset 0x183487a20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 