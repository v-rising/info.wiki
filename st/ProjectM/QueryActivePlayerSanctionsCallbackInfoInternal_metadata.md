Type: Epic.OnlineServices.Sanctions.QueryActivePlayerSanctionsCallbackInfoInternal:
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

	Field: m_TargetUserId
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_LocalUserId
		Type: System.IntPtr
		Offset in Defining Type: 0x18
		Has Default: False

	Method: get_ResultCode:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x00704770
		Ram Offset 0x180705370
		Virtual Method Slot: 65535

	Method: get_ClientData:
		Accessibility: Public
		Return Type: System.Object
		File Offset 0x04AEEA40
		Ram Offset 0x184aef640
		Virtual Method Slot: 65535

	Method: get_ClientDataAddress:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x00DB49C0
		Ram Offset 0x180db55c0
		Virtual Method Slot: 4

	Method: get_TargetUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x04AEEB30
		Ram Offset 0x184aef730
		Virtual Method Slot: 65535

	Method: get_LocalUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x04AEEAB0
		Ram Offset 0x184aef6b0
		Virtual Method Slot: 65535
