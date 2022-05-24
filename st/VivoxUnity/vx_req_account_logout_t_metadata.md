Type: vx_req_account_logout_t:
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
		File Offset 0x03D03760
		Ram Offset 0x183d04360
		Virtual Method Slot: 1

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03D035D0
		Ram Offset 0x183d041d0
		Virtual Method Slot: 4

	Method: Dispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03D03640
		Ram Offset 0x183d04240
		Virtual Method Slot: 5

		Parameter 0:
			Name: disposing
			Type: System.Boolean
			Default Value: 
	Method: op_Implicit:
		Accessibility: Public
		Return Type: vx_req_base_t
		File Offset 0x03D03980
		Ram Offset 0x183d04580
		Virtual Method Slot: 65535

		Parameter 0:
			Name: t
			Type: vx_req_account_logout_t
			Default Value: 
	Method: get_base_:
		Accessibility: Public
		Return Type: vx_req_base_t
		File Offset 0x03D03870
		Ram Offset 0x183d04470
		Virtual Method Slot: 65535

	Method: set_account_handle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03D03A90
		Ram Offset 0x183d04690
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03D037D0
		Ram Offset 0x183d043d0
		Virtual Method Slot: 65535
