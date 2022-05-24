Type: Epic.OnlineServices.Sessions.SessionDetailsInfoInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_SessionId
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_HostAddress
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_NumOpenPublicConnections
		Type: System.UInt32
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_Settings
		Type: System.IntPtr
		Offset in Defining Type: 0x20
		Has Default: False

	Method: get_SessionId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02125CA0
		Ram Offset 0x182126ea0
		Virtual Method Slot: 65535

	Method: set_SessionId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02125E00
		Ram Offset 0x182127000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_HostAddress:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02125C30
		Ram Offset 0x182126e30
		Virtual Method Slot: 65535

	Method: set_HostAddress:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02125D90
		Ram Offset 0x182126f90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_NumOpenPublicConnections:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x00CCBA00
		Ram Offset 0x180cccc00
		Virtual Method Slot: 65535

	Method: set_NumOpenPublicConnections:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00E10B80
		Ram Offset 0x180e11d80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: get_Settings:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Sessions.SessionDetailsSettings
		File Offset 0x02125D10
		Ram Offset 0x182126f10
		Virtual Method Slot: 65535

	Method: set_Settings:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02125E70
		Ram Offset 0x182127070
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Sessions.SessionDetailsSettings
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02125B40
		Ram Offset 0x182126d40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Sessions.SessionDetailsInfo
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02125AB0
		Ram Offset 0x182126cb0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02125A30
		Ram Offset 0x182126c30
		Virtual Method Slot: 5
