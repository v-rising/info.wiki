Type: Epic.OnlineServices.CustomInvites.SendCustomInviteCallbackInfoInternal:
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

	Field: m_TargetUserIds
		Type: System.IntPtr
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_TargetUserIdsCount
		Type: System.UInt32
		Offset in Defining Type: 0x20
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
		File Offset 0x04BF4580
		Ram Offset 0x184bf5180
		Virtual Method Slot: 65535

	Method: get_ClientDataAddress:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x00DB49C0
		Ram Offset 0x180db55c0
		Virtual Method Slot: 4

	Method: get_LocalUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x04BF45F0
		Ram Offset 0x184bf51f0
		Virtual Method Slot: 65535

	Method: get_TargetUserIds:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId[]
		File Offset 0x04BF4670
		Ram Offset 0x184bf5270
		Virtual Method Slot: 65535
