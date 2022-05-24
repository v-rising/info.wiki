Type: Epic.OnlineServices.Lobby.AttributeDataInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_Key
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_Value
		Type: Epic.OnlineServices.Lobby.AttributeDataValueInternal
		Offset in Defining Type: 0x10
		Has Default: False

	Method: get_Key:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x022D3830
		Ram Offset 0x1822d4a30
		Virtual Method Slot: 65535

	Method: set_Key:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022D3A30
		Ram Offset 0x1822d4c30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_Value:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Lobby.AttributeDataValue
		File Offset 0x022D38A0
		Ram Offset 0x1822d4aa0
		Virtual Method Slot: 65535

	Method: set_Value:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022D3AA0
		Ram Offset 0x1822d4ca0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Lobby.AttributeDataValue
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022D35F0
		Ram Offset 0x1822d47f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Lobby.AttributeData
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022D3690
		Ram Offset 0x1822d4890
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022D3460
		Ram Offset 0x1822d4660
		Virtual Method Slot: 5
