Type: vx_req_base_t:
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
	Method: getCPtr:
		Accessibility: Assembly
		Return Type: System.Runtime.InteropServices.HandleRef
		File Offset 0x055F0890
		Ram Offset 0x1855f1a90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: obj
			Type: vx_req_base_t
			Default Value: 
	Method: Finalize:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x055F0820
		Ram Offset 0x1855f1a20
		Virtual Method Slot: 1

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x055F07B0
		Ram Offset 0x1855f19b0
		Virtual Method Slot: 4

	Method: Dispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x055F0690
		Ram Offset 0x1855f1890
		Virtual Method Slot: 5

		Parameter 0:
			Name: disposing
			Type: System.Boolean
			Default Value: 
	Method: set_cookie:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x055F0980
		Ram Offset 0x1855f1b80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_cookie:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x055F0910
		Ram Offset 0x1855f1b10
		Virtual Method Slot: 65535
