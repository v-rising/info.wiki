Type: Epic.OnlineServices.Ecom.QueryOwnershipCallbackInfoInternal:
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

	Field: m_ItemOwnership
		Type: System.IntPtr
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_ItemOwnershipCount
		Type: System.UInt32
		Offset in Defining Type: 0x20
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
		File Offset 0x028EEBD0
		Ram Offset 0x1828efdd0
		Virtual Method Slot: 65535

	Method: get_ClientDataAddress:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x00D2CE90
		Ram Offset 0x180d2e090
		Virtual Method Slot: 4

	Method: get_LocalUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.EpicAccountId
		File Offset 0x028EECD0
		Ram Offset 0x1828efed0
		Virtual Method Slot: 65535

	Method: get_ItemOwnership:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Ecom.ItemOwnership[]
		File Offset 0x028EEC40
		Ram Offset 0x1828efe40
		Virtual Method Slot: 65535
