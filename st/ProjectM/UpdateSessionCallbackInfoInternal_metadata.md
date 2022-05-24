Type: Epic.OnlineServices.Sessions.UpdateSessionCallbackInfoInternal:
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

	Field: m_SessionName
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_SessionId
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
		File Offset 0x04A82290
		Ram Offset 0x184a82e90
		Virtual Method Slot: 65535

	Method: get_ClientDataAddress:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x00DB49C0
		Ram Offset 0x180db55c0
		Virtual Method Slot: 4

	Method: get_SessionName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04A82370
		Ram Offset 0x184a82f70
		Virtual Method Slot: 65535

	Method: get_SessionId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04A82300
		Ram Offset 0x184a82f00
		Virtual Method Slot: 65535
