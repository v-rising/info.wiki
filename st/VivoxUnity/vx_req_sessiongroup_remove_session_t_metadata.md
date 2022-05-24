Type: vx_req_sessiongroup_remove_session_t:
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
		File Offset 0x03D08120
		Ram Offset 0x183d08d20
		Virtual Method Slot: 1

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03D07F90
		Ram Offset 0x183d08b90
		Virtual Method Slot: 4

	Method: Dispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03D08000
		Ram Offset 0x183d08c00
		Virtual Method Slot: 5

		Parameter 0:
			Name: disposing
			Type: System.Boolean
			Default Value: 
	Method: op_Implicit:
		Accessibility: Public
		Return Type: vx_req_base_t
		File Offset 0x03D08340
		Ram Offset 0x183d08f40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: t
			Type: vx_req_sessiongroup_remove_session_t
			Default Value: 
	Method: get_base_:
		Accessibility: Public
		Return Type: vx_req_base_t
		File Offset 0x03D08230
		Ram Offset 0x183d08e30
		Virtual Method Slot: 65535

	Method: set_session_handle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03D08450
		Ram Offset 0x183d09050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_sessiongroup_handle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03D084D0
		Ram Offset 0x183d090d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03D08190
		Ram Offset 0x183d08d90
		Virtual Method Slot: 65535
