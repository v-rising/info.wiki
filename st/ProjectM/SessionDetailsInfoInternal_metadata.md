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
		File Offset 0x048CCA40
		Ram Offset 0x1848cd640
		Virtual Method Slot: 65535

	Method: set_SessionId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048CCBA0
		Ram Offset 0x1848cd7a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_HostAddress:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x048CC9D0
		Ram Offset 0x1848cd5d0
		Virtual Method Slot: 65535

	Method: set_HostAddress:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048CCB30
		Ram Offset 0x1848cd730
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_NumOpenPublicConnections:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x005DA200
		Ram Offset 0x1805dae00
		Virtual Method Slot: 65535

	Method: set_NumOpenPublicConnections:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005DA210
		Ram Offset 0x1805dae10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: get_Settings:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Sessions.SessionDetailsSettings
		File Offset 0x048CCAB0
		Ram Offset 0x1848cd6b0
		Virtual Method Slot: 65535

	Method: set_Settings:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048CCC10
		Ram Offset 0x1848cd810
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Sessions.SessionDetailsSettings
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048CC8E0
		Ram Offset 0x1848cd4e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Sessions.SessionDetailsInfo
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048CC850
		Ram Offset 0x1848cd450
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048CC7D0
		Ram Offset 0x1848cd3d0
		Virtual Method Slot: 5
