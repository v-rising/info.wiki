Type: vx_evt_account_login_state_change_t:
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
		File Offset 0x034B0E70
		Ram Offset 0x1834b2070
		Virtual Method Slot: 1

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x034B0C70
		Ram Offset 0x1834b1e70
		Virtual Method Slot: 4

	Method: Dispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x034B0CE0
		Ram Offset 0x1834b1ee0
		Virtual Method Slot: 5

		Parameter 0:
			Name: disposing
			Type: System.Boolean
			Default Value: 
	Method: get_state:
		Accessibility: Public
		Return Type: vx_login_state_change_state
		File Offset 0x034B0FC0
		Ram Offset 0x1834b21c0
		Virtual Method Slot: 65535

	Method: get_account_handle:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x034B0EE0
		Ram Offset 0x1834b20e0
		Virtual Method Slot: 65535
