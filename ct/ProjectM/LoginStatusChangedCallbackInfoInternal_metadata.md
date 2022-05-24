Type: Epic.OnlineServices.Auth.LoginStatusChangedCallbackInfoInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ICallbackInfoInternal

	Field: m_ClientData
		Type: System.IntPtr
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_LocalUserId
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_PrevStatus
		Type: Epic.OnlineServices.LoginStatus
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_CurrentStatus
		Type: Epic.OnlineServices.LoginStatus
		Offset in Defining Type: 0x14
		Has Default: False

	Method: get_ClientData:
		Accessibility: Public
		Return Type: System.Object
		File Offset 0x02EF9D60
		Ram Offset 0x182efaf60
		Virtual Method Slot: 65535

	Method: get_ClientDataAddress:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x00D94890
		Ram Offset 0x180d95a90
		Virtual Method Slot: 4

	Method: get_LocalUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.EpicAccountId
		File Offset 0x02EF9EC0
		Ram Offset 0x182efb0c0
		Virtual Method Slot: 65535

	Method: get_PrevStatus:
		Accessibility: Public
		Return Type: Epic.OnlineServices.LoginStatus
		File Offset 0x00C71E00
		Ram Offset 0x180c73000
		Virtual Method Slot: 65535

	Method: get_CurrentStatus:
		Accessibility: Public
		Return Type: Epic.OnlineServices.LoginStatus
		File Offset 0x00C71F00
		Ram Offset 0x180c73100
		Virtual Method Slot: 65535
