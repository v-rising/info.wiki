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
		File Offset 0x00D2CE90
		Ram Offset 0x180d2e090
		Virtual Method Slot: 65535

	Method: set_Reserved:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DCA7D0
		Ram Offset 0x181dcb9d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.IntPtr
			Default Value: 
	Method: get_OptionalInternalDirectory:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x022C8410
		Ram Offset 0x1822c9610
		Virtual Method Slot: 65535

	Method: set_OptionalInternalDirectory:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022C84F0
		Ram Offset 0x1822c96f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_OptionalExternalDirectory:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x022C83A0
		Ram Offset 0x1822c95a0
		Virtual Method Slot: 65535

	Method: set_OptionalExternalDirectory:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022C8480
		Ram Offset 0x1822c9680
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022C8230
		Ram Offset 0x1822c9430
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Platform.AndroidInitializeOptionsSystemInitializeOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022C8310
		Ram Offset 0x1822c9510
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022C81B0
		Ram Offset 0x1822c93b0
		Virtual Method Slot: 5
