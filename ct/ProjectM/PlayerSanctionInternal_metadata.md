Type: Epic.OnlineServices.Sanctions.PlayerSanctionInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_TimePlaced
		Type: System.Int64
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_Action
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_TimeExpires
		Type: System.Int64
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_ReferenceId
		Type: System.IntPtr
		Offset in Defining Type: 0x20
		Has Default: False

	Method: get_TimePlaced:
		Accessibility: Public
		Return Type: System.Int64
		File Offset 0x00D2CE90
		Ram Offset 0x180d2e090
		Virtual Method Slot: 65535

	Method: set_TimePlaced:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DCA7D0
		Ram Offset 0x181dcb9d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int64
			Default Value: 
	Method: get_Action:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0203BDA0
		Ram Offset 0x18203cfa0
		Virtual Method Slot: 65535

	Method: set_Action:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0203BE80
		Ram Offset 0x18203d080
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_TimeExpires:
		Accessibility: Public
		Return Type: System.Int64
		File Offset 0x00C71E40
		Ram Offset 0x180c73040
		Virtual Method Slot: 65535

	Method: set_TimeExpires:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0203BF60
		Ram Offset 0x18203d160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int64
			Default Value: 
	Method: get_ReferenceId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0203BE10
		Ram Offset 0x18203d010
		Virtual Method Slot: 65535

	Method: set_ReferenceId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0203BEF0
		Ram Offset 0x18203d0f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0203BC20
		Ram Offset 0x18203ce20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Sanctions.PlayerSanction
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0203BD10
		Ram Offset 0x18203cf10
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0203BBB0
		Ram Offset 0x18203cdb0
		Virtual Method Slot: 5
