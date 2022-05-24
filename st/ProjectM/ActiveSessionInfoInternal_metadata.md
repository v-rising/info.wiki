Type: Epic.OnlineServices.Sessions.ActiveSessionInfoInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_SessionName
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_LocalUserId
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_State
		Type: Epic.OnlineServices.Sessions.OnlineSessionState
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_SessionDetails
		Type: System.IntPtr
		Offset in Defining Type: 0x20
		Has Default: False

	Method: get_SessionName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0494CD60
		Ram Offset 0x18494d960
		Virtual Method Slot: 65535

	Method: set_SessionName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0494CEC0
		Ram Offset 0x18494dac0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_LocalUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x0494CC60
		Ram Offset 0x18494d860
		Virtual Method Slot: 65535

	Method: set_LocalUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0494CDD0
		Ram Offset 0x18494d9d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: get_State:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Sessions.OnlineSessionState
		File Offset 0x005DA200
		Ram Offset 0x1805dae00
		Virtual Method Slot: 65535

	Method: set_State:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005DA210
		Ram Offset 0x1805dae10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Sessions.OnlineSessionState
			Default Value: 
	Method: get_SessionDetails:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Sessions.SessionDetailsInfo
		File Offset 0x0494CCE0
		Ram Offset 0x18494d8e0
		Virtual Method Slot: 65535

	Method: set_SessionDetails:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0494CE40
		Ram Offset 0x18494da40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Sessions.SessionDetailsInfo
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0494CAE0
		Ram Offset 0x18494d6e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Sessions.ActiveSessionInfo
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0494CBD0
		Ram Offset 0x18494d7d0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0494CA60
		Ram Offset 0x18494d660
		Virtual Method Slot: 5
