Type: vx_sdk_config_t:
	Base Class: 
		System.Object

	Interfaces:
		System.IDisposable

	Static Field: configSize
		Type: System.UInt32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: swigCPtr
		Type: System.Runtime.InteropServices.HandleRef
		Offset in Defining Type: 0x10
		Has Default: False

	Field: swigCMemOwn
		Type: System.Boolean
		Offset in Defining Type: 0x20
		Has Default: False

	Method: .ctor:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x034AF720
		Ram Offset 0x1834b0920
		Virtual Method Slot: 65535

		Parameter 0:
			Name: cPtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: cMemoryOwn
			Type: System.Boolean
			Default Value: 
	Method: getCPtr:
		Accessibility: Assembly
		Return Type: System.Runtime.InteropServices.HandleRef
		File Offset 0x055F5F70
		Ram Offset 0x1855f7170
		Virtual Method Slot: 65535

		Parameter 0:
			Name: obj
			Type: vx_sdk_config_t
			Default Value: 
	Method: Finalize:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x055F5DF0
		Ram Offset 0x1855f6ff0
		Virtual Method Slot: 1

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x055F5D80
		Ram Offset 0x1855f6f80
		Virtual Method Slot: 4

	Method: Dispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x055F5C60
		Ram Offset 0x1855f6e60
		Virtual Method Slot: 5

		Parameter 0:
			Name: disposing
			Type: System.Boolean
			Default Value: 
	Method: set_app_id:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x055F5FF0
		Ram Offset 0x1855f71f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x055F5ED0
		Ram Offset 0x1855f70d0
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x055F5E60
		Ram Offset 0x1855f7060
		Virtual Method Slot: 65535
