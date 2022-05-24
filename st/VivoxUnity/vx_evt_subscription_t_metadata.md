Type: vx_evt_subscription_t:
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
		File Offset 0x03D00F60
		Ram Offset 0x183d01b60
		Virtual Method Slot: 1

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03D00DD0
		Ram Offset 0x183d019d0
		Virtual Method Slot: 4

	Method: Dispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03D00E40
		Ram Offset 0x183d01a40
		Virtual Method Slot: 5

		Parameter 0:
			Name: disposing
			Type: System.Boolean
			Default Value: 
	Method: get_account_handle:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03D00FD0
		Ram Offset 0x183d01bd0
		Virtual Method Slot: 65535

	Method: get_buddy_uri:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03D01040
		Ram Offset 0x183d01c40
		Virtual Method Slot: 65535

	Method: get_displayname:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03D010B0
		Ram Offset 0x183d01cb0
		Virtual Method Slot: 65535
