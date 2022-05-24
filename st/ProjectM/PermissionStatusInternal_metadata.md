Type: Epic.OnlineServices.KWS.PermissionStatusInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_Name
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_Status
		Type: Epic.OnlineServices.KWS.KWSPermissionStatus
		Offset in Defining Type: 0x10
		Has Default: False

	Method: get_Name:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04B6E8B0
		Ram Offset 0x184b6f4b0
		Virtual Method Slot: 65535

	Method: set_Name:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B6E920
		Ram Offset 0x184b6f520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_Status:
		Accessibility: Public
		Return Type: Epic.OnlineServices.KWS.KWSPermissionStatus
		File Offset 0x004C2320
		Ram Offset 0x1804c2f20
		Virtual Method Slot: 65535

	Method: set_Status:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D927F0
		Ram Offset 0x180d933f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.KWS.KWSPermissionStatus
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B6E780
		Ram Offset 0x184b6f380
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.KWS.PermissionStatus
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B6E820
		Ram Offset 0x184b6f420
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B6E720
		Ram Offset 0x184b6f320
		Virtual Method Slot: 5
