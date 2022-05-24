Type: Epic.OnlineServices.CustomInvites.FinalizeInviteOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_TargetUserId
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_LocalUserId
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_CustomInviteId
		Type: System.IntPtr
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_ProcessingResult
		Type: Epic.OnlineServices.Result
		Offset in Defining Type: 0x20
		Has Default: False

	Method: set_TargetUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02260DC0
		Ram Offset 0x182261fc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: set_LocalUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02260D50
		Ram Offset 0x182261f50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: set_CustomInviteId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02260CE0
		Ram Offset 0x182261ee0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_ProcessingResult:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D7A390
		Ram Offset 0x180d7b590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Result
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02260BB0
		Ram Offset 0x182261db0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.CustomInvites.FinalizeInviteOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02260B20
		Ram Offset 0x182261d20
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02260AA0
		Ram Offset 0x182261ca0
		Virtual Method Slot: 5
