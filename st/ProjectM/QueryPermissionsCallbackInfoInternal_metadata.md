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
		File Offset 0x00704770
		Ram Offset 0x180705370
		Virtual Method Slot: 65535

	Method: get_ClientData:
		Accessibility: Public
		Return Type: System.Object
		File Offset 0x04AF72B0
		Ram Offset 0x184af7eb0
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
		File Offset 0x04AF7470
		Ram Offset 0x184af8070
		Virtual Method Slot: 65535

	Method: get_KWSUserId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04AF7400
		Ram Offset 0x184af8000
		Virtual Method Slot: 65535

	Method: get_DateOfBirth:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04AF7320
		Ram Offset 0x184af7f20
		Virtual Method Slot: 65535

	Method: get_IsMinor:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04AF7390
		Ram Offset 0x184af7f90
		Virtual Method Slot: 65535
