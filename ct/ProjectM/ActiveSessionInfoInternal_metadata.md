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
		File Offset 0x022E7C90
		Ram Offset 0x1822e8e90
		Virtual Method Slot: 65535

	Method: set_SessionName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022E7DF0
		Ram Offset 0x1822e8ff0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_LocalUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x022E7B90
		Ram Offset 0x1822e8d90
		Virtual Method Slot: 65535

	Method: set_LocalUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022E7D00
		Ram Offset 0x1822e8f00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: get_State:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Sessions.OnlineSessionState
		File Offset 0x00CCBA00
		Ram Offset 0x180cccc00
		Virtual Method Slot: 65535

	Method: set_State:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00E10B80
		Ram Offset 0x180e11d80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Sessions.OnlineSessionState
			Default Value: 
	Method: get_SessionDetails:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Sessions.SessionDetailsInfo
		File Offset 0x022E7C10
		Ram Offset 0x1822e8e10
		Virtual Method Slot: 65535

	Method: set_SessionDetails:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022E7D70
		Ram Offset 0x1822e8f70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Sessions.SessionDetailsInfo
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022E7A10
		Ram Offset 0x1822e8c10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Sessions.ActiveSessionInfo
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022E7B00
		Ram Offset 0x1822e8d00
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022E7990
		Ram Offset 0x1822e8b90
		Virtual Method Slot: 5
