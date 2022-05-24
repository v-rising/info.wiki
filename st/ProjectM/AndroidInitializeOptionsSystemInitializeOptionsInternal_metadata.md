Type: Epic.OnlineServices.Platform.AndroidInitializeOptionsSystemInitializeOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_Reserved
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_OptionalInternalDirectory
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_OptionalExternalDirectory
		Type: System.IntPtr
		Offset in Defining Type: 0x18
		Has Default: False

	Method: get_Reserved:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x00DB49C0
		Ram Offset 0x180db55c0
		Virtual Method Slot: 65535

	Method: set_Reserved:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DBD5A0
		Ram Offset 0x180dbe1a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.IntPtr
			Default Value: 
	Method: get_OptionalInternalDirectory:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0492EF10
		Ram Offset 0x18492fb10
		Virtual Method Slot: 65535

	Method: set_OptionalInternalDirectory:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0492EFF0
		Ram Offset 0x18492fbf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_OptionalExternalDirectory:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0492EEA0
		Ram Offset 0x18492faa0
		Virtual Method Slot: 65535

	Method: set_OptionalExternalDirectory:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0492EF80
		Ram Offset 0x18492fb80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0492ED30
		Ram Offset 0x18492f930
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Platform.AndroidInitializeOptionsSystemInitializeOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0492EE10
		Ram Offset 0x18492fa10
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0492ECB0
		Ram Offset 0x18492f8b0
		Virtual Method Slot: 5
