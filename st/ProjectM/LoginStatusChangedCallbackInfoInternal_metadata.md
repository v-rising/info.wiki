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
		File Offset 0x04C250B0
		Ram Offset 0x184c25cb0
		Virtual Method Slot: 65535

	Method: get_ClientDataAddress:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x00704680
		Ram Offset 0x180705280
		Virtual Method Slot: 4

	Method: get_LocalUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.EpicAccountId
		File Offset 0x04C25210
		Ram Offset 0x184c25e10
		Virtual Method Slot: 65535

	Method: get_PrevStatus:
		Accessibility: Public
		Return Type: Epic.OnlineServices.LoginStatus
		File Offset 0x004C2320
		Ram Offset 0x1804c2f20
		Virtual Method Slot: 65535

	Method: get_CurrentStatus:
		Accessibility: Public
		Return Type: Epic.OnlineServices.LoginStatus
		File Offset 0x0022CC70
		Ram Offset 0x18022d870
		Virtual Method Slot: 65535
