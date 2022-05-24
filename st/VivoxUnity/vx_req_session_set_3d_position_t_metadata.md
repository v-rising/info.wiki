Type: vx_req_session_set_3d_position_t:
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
		File Offset 0x03D06DC0
		Ram Offset 0x183d079c0
		Virtual Method Slot: 1

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03D06C30
		Ram Offset 0x183d07830
		Virtual Method Slot: 4

	Method: Dispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03D06CA0
		Ram Offset 0x183d078a0
		Virtual Method Slot: 5

		Parameter 0:
			Name: disposing
			Type: System.Boolean
			Default Value: 
	Method: op_Implicit:
		Accessibility: Public
		Return Type: vx_req_base_t
		File Offset 0x03D07090
		Ram Offset 0x183d07c90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: t
			Type: vx_req_session_set_3d_position_t
			Default Value: 
	Method: get_base_:
		Accessibility: Public
		Return Type: vx_req_base_t
		File Offset 0x03D06F80
		Ram Offset 0x183d07b80
		Virtual Method Slot: 65535

	Method: set_session_handle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03D071A0
		Ram Offset 0x183d07da0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03D06EE0
		Ram Offset 0x183d07ae0
		Virtual Method Slot: 65535

	Method: Set3DPosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03D06E30
		Ram Offset 0x183d07a30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: speakerPos
			Type: System.Single[]
			Default Value: 
		Parameter 1:
			Name: listenerPos
			Type: System.Single[]
			Default Value: 
		Parameter 2:
			Name: listenerAtOrient
			Type: System.Single[]
			Default Value: 
		Parameter 3:
			Name: listenerUpOrient
			Type: System.Single[]
			Default Value: 