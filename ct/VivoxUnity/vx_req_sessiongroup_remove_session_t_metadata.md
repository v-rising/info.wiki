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
		File Offset 0x055F2F30
		Ram Offset 0x1855f4130
		Virtual Method Slot: 1

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x055F2DA0
		Ram Offset 0x1855f3fa0
		Virtual Method Slot: 4

	Method: Dispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x055F2E10
		Ram Offset 0x1855f4010
		Virtual Method Slot: 5

		Parameter 0:
			Name: disposing
			Type: System.Boolean
			Default Value: 
	Method: op_Implicit:
		Accessibility: Public
		Return Type: vx_req_base_t
		File Offset 0x055F3150
		Ram Offset 0x1855f4350
		Virtual Method Slot: 65535

		Parameter 0:
			Name: t
			Type: vx_req_sessiongroup_remove_session_t
			Default Value: 
	Method: get_base_:
		Accessibility: Public
		Return Type: vx_req_base_t
		File Offset 0x055F3040
		Ram Offset 0x1855f4240
		Virtual Method Slot: 65535

	Method: set_session_handle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x055F3260
		Ram Offset 0x1855f4460
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_sessiongroup_handle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x055F32E0
		Ram Offset 0x1855f44e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x055F2FA0
		Ram Offset 0x1855f41a0
		Virtual Method Slot: 65535
