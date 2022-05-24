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
		File Offset 0x0198FCF0
		Ram Offset 0x1819908f0
		Virtual Method Slot: 1

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0198FAF0
		Ram Offset 0x1819906f0
		Virtual Method Slot: 4

	Method: Dispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0198FB60
		Ram Offset 0x181990760
		Virtual Method Slot: 5

		Parameter 0:
			Name: disposing
			Type: System.Boolean
			Default Value: 
	Method: get_state:
		Accessibility: Public
		Return Type: vx_login_state_change_state
		File Offset 0x0198FE40
		Ram Offset 0x181990a40
		Virtual Method Slot: 65535

	Method: get_account_handle:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0198FD60
		Ram Offset 0x181990960
		Virtual Method Slot: 65535
