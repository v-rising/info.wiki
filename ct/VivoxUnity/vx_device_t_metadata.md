Type: vx_device_t:
	Base Class: 
		System.Object

	Interfaces:
		System.IDisposable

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
	Method: Finalize:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x034AF6B0
		Ram Offset 0x1834b08b0
		Virtual Method Slot: 1

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x034AF640
		Ram Offset 0x1834b0840
		Virtual Method Slot: 4

	Method: Dispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x034AF4B0
		Ram Offset 0x1834b06b0
		Virtual Method Slot: 5

		Parameter 0:
			Name: disposing
			Type: System.Boolean
			Default Value: 
	Method: get_device:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x034AF790
		Ram Offset 0x1834b0990
		Virtual Method Slot: 65535

	Method: get_display_name:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x034AF870
		Ram Offset 0x1834b0a70
		Virtual Method Slot: 65535
