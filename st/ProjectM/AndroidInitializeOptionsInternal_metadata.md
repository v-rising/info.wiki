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
		File Offset 0x00DBD5A0
		Ram Offset 0x180dbe1a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.IntPtr
			Default Value: 
	Method: set_ReallocateMemoryFunction:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x004AC520
		Ram Offset 0x1804ad120
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.IntPtr
			Default Value: 
	Method: set_ReleaseMemoryFunction:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A1F020
		Ram Offset 0x181a1fc20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.IntPtr
			Default Value: 
	Method: set_ProductName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0492EB50
		Ram Offset 0x18492f750
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_ProductVersion:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0492EBC0
		Ram Offset 0x18492f7c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_Reserved:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02307950
		Ram Offset 0x182308550
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.IntPtr
			Default Value: 
	Method: set_SystemInitializeOptions:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0492EC30
		Ram Offset 0x18492f830
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Platform.AndroidInitializeOptionsSystemInitializeOptions
			Default Value: 
	Method: set_OverrideThreadAffinity:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0492EAD0
		Ram Offset 0x18492f6d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Platform.InitializeThreadAffinity
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0492E920
		Ram Offset 0x18492f520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Platform.AndroidInitializeOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0492EA40
		Ram Offset 0x18492f640
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0492E870
		Ram Offset 0x18492f470
		Virtual Method Slot: 5
