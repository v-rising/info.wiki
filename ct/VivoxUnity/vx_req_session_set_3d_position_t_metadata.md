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
		File Offset 0x055F1BD0
		Ram Offset 0x1855f2dd0
		Virtual Method Slot: 1

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x055F1A40
		Ram Offset 0x1855f2c40
		Virtual Method Slot: 4

	Method: Dispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x055F1AB0
		Ram Offset 0x1855f2cb0
		Virtual Method Slot: 5

		Parameter 0:
			Name: disposing
			Type: System.Boolean
			Default Value: 
	Method: op_Implicit:
		Accessibility: Public
		Return Type: vx_req_base_t
		File Offset 0x055F1EA0
		Ram Offset 0x1855f30a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: t
			Type: vx_req_session_set_3d_position_t
			Default Value: 
	Method: get_base_:
		Accessibility: Public
		Return Type: vx_req_base_t
		File Offset 0x055F1D90
		Ram Offset 0x1855f2f90
		Virtual Method Slot: 65535

	Method: set_session_handle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x055F1FB0
		Ram Offset 0x1855f31b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x055F1CF0
		Ram Offset 0x1855f2ef0
		Virtual Method Slot: 65535

	Method: Set3DPosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x055F1C40
		Ram Offset 0x1855f2e40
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