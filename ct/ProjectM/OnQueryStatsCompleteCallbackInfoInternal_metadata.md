Type: Epic.OnlineServices.Stats.OnQueryStatsCompleteCallbackInfoInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ICallbackInfoInternal

	Field: m_ResultCode
		Type: Epic.OnlineServices.Result
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_ClientData
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_LocalUserId
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_TargetUserId
		Type: System.IntPtr
		Offset in Defining Type: 0x18
		Has Default: False

	Method: get_ResultCode:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x00D2CE80
		Ram Offset 0x180d2e080
		Virtual Method Slot: 65535

	Method: get_ClientData:
		Accessibility: Public
		Return Type: System.Object
		File Offset 0x035E01E0
		Ram Offset 0x1835e13e0
		Virtual Method Slot: 65535

	Method: get_ClientDataAddress:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x00D2CE90
		Ram Offset 0x180d2e090
		Virtual Method Slot: 4

	Method: get_LocalUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x035E0250
		Ram Offset 0x1835e1450
		Virtual Method Slot: 65535

	Method: get_TargetUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x035E02D0
		Ram Offset 0x1835e14d0
		Virtual Method Slot: 65535
