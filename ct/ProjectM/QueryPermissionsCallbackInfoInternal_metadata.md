Type: Epic.OnlineServices.KWS.QueryPermissionsCallbackInfoInternal:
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

	Field: m_KWSUserId
		Type: System.IntPtr
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_DateOfBirth
		Type: System.IntPtr
		Offset in Defining Type: 0x20
		Has Default: False

	Field: m_IsMinor
		Type: System.Int32
		Offset in Defining Type: 0x28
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
		File Offset 0x028EFC40
		Ram Offset 0x1828f0e40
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
		File Offset 0x028EFE00
		Ram Offset 0x1828f1000
		Virtual Method Slot: 65535

	Method: get_KWSUserId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x028EFD90
		Ram Offset 0x1828f0f90
		Virtual Method Slot: 65535

	Method: get_DateOfBirth:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x028EFCB0
		Ram Offset 0x1828f0eb0
		Virtual Method Slot: 65535

	Method: get_IsMinor:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x028EFD20
		Ram Offset 0x1828f0f20
		Virtual Method Slot: 65535
