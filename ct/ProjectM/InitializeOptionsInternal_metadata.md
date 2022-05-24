Type: Epic.OnlineServices.Platform.InitializeOptionsInternal:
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
		File Offset 0x02963680
		Ram Offset 0x182964880
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_ProductVersion:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x029636F0
		Ram Offset 0x1829648f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_SystemInitializeOptions:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01047550
		Ram Offset 0x181048750
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.IntPtr
			Default Value: 
	Method: set_OverrideThreadAffinity:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02963600
		Ram Offset 0x182964800
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Platform.InitializeThreadAffinity
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02963380
		Ram Offset 0x182964580
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Platform.InitializeOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02963570
		Ram Offset 0x182964770
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x029632D0
		Ram Offset 0x1829644d0
		Virtual Method Slot: 5
