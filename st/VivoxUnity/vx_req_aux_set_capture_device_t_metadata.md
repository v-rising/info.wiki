Type: vx_req_aux_set_capture_device_t:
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
	Method: Finalize:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03D04620
		Ram Offset 0x183d05220
		Virtual Method Slot: 1

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03D045B0
		Ram Offset 0x183d051b0
		Virtual Method Slot: 4

	Method: Dispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03D04490
		Ram Offset 0x183d05090
		Virtual Method Slot: 5

		Parameter 0:
			Name: disposing
			Type: System.Boolean
			Default Value: 
	Method: op_Implicit:
		Accessibility: Public
		Return Type: vx_req_base_t
		File Offset 0x03D04840
		Ram Offset 0x183d05440
		Virtual Method Slot: 65535

		Parameter 0:
			Name: t
			Type: vx_req_aux_set_capture_device_t
			Default Value: 
	Method: get_base_:
		Accessibility: Public
		Return Type: vx_req_base_t
		File Offset 0x03D04730
		Ram Offset 0x183d05330
		Virtual Method Slot: 65535

	Method: set_capture_device_specifier:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03D04950
		Ram Offset 0x183d05550
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03D04690
		Ram Offset 0x183d05290
		Virtual Method Slot: 65535
