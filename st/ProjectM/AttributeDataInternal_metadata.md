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
		File Offset 0x0493A320
		Ram Offset 0x18493af20
		Virtual Method Slot: 65535

	Method: set_Key:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0493A520
		Ram Offset 0x18493b120
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_Value:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Lobby.AttributeDataValue
		File Offset 0x0493A390
		Ram Offset 0x18493af90
		Virtual Method Slot: 65535

	Method: set_Value:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0493A590
		Ram Offset 0x18493b190
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Lobby.AttributeDataValue
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0493A0E0
		Ram Offset 0x18493ace0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Lobby.AttributeData
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0493A180
		Ram Offset 0x18493ad80
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04939F50
		Ram Offset 0x18493ab50
		Virtual Method Slot: 5
