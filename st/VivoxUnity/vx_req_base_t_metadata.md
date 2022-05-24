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
		File Offset 0x0198E5A0
		Ram Offset 0x18198f1a0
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
		File Offset 0x03D05A80
		Ram Offset 0x183d06680
		Virtual Method Slot: 65535

		Parameter 0:
			Name: obj
			Type: vx_req_base_t
			Default Value: 
	Method: Finalize:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03D05A10
		Ram Offset 0x183d06610
		Virtual Method Slot: 1

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03D059A0
		Ram Offset 0x183d065a0
		Virtual Method Slot: 4

	Method: Dispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03D05880
		Ram Offset 0x183d06480
		Virtual Method Slot: 5

		Parameter 0:
			Name: disposing
			Type: System.Boolean
			Default Value: 
	Method: set_cookie:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03D05B70
		Ram Offset 0x183d06770
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_cookie:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03D05B00
		Ram Offset 0x183d06700
		Virtual Method Slot: 65535
