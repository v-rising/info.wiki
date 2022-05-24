Type: Epic.OnlineServices.Platform.AndroidInitializeOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_AllocateMemoryFunction
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_ReallocateMemoryFunction
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_ReleaseMemoryFunction
		Type: System.IntPtr
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_ProductName
		Type: System.IntPtr
		Offset in Defining Type: 0x20
		Has Default: False

	Field: m_ProductVersion
		Type: System.IntPtr
		Offset in Defining Type: 0x28
		Has Default: False

	Field: m_Reserved
		Type: System.IntPtr
		Offset in Defining Type: 0x30
		Has Default: False

	Field: m_SystemInitializeOptions
		Type: System.IntPtr
		Offset in Defining Type: 0x38
		Has Default: False

	Field: m_OverrideThreadAffinity
		Type: System.IntPtr
		Offset in Defining Type: 0x40
		Has Default: False

	Method: set_AllocateMemoryFunction:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DCA7D0
		Ram Offset 0x181dcb9d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.IntPtr
			Default Value: 
	Method: set_ReallocateMemoryFunction:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x010395A0
		Ram Offset 0x18103a7a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.IntPtr
			Default Value: 
	Method: set_ReleaseMemoryFunction:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0203BF60
		Ram Offset 0x18203d160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.IntPtr
			Default Value: 
	Method: set_ProductName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022C8040
		Ram Offset 0x1822c9240
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_ProductVersion:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022C80B0
		Ram Offset 0x1822c92b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_Reserved:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022C8120
		Ram Offset 0x1822c9320
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.IntPtr
			Default Value: 
	Method: set_SystemInitializeOptions:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022C8130
		Ram Offset 0x1822c9330
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Platform.AndroidInitializeOptionsSystemInitializeOptions
			Default Value: 
	Method: set_OverrideThreadAffinity:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022C7FC0
		Ram Offset 0x1822c91c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Platform.InitializeThreadAffinity
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022C7E10
		Ram Offset 0x1822c9010
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Platform.AndroidInitializeOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022C7F30
		Ram Offset 0x1822c9130
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022C7D60
		Ram Offset 0x1822c8f60
		Virtual Method Slot: 5
