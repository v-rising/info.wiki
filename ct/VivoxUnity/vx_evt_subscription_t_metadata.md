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
		File Offset 0x055EBD70
		Ram Offset 0x1855ecf70
		Virtual Method Slot: 1

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x055EBBE0
		Ram Offset 0x1855ecde0
		Virtual Method Slot: 4

	Method: Dispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x055EBC50
		Ram Offset 0x1855ece50
		Virtual Method Slot: 5

		Parameter 0:
			Name: disposing
			Type: System.Boolean
			Default Value: 
	Method: get_account_handle:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x055EBDE0
		Ram Offset 0x1855ecfe0
		Virtual Method Slot: 65535

	Method: get_buddy_uri:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x055EBE50
		Ram Offset 0x1855ed050
		Virtual Method Slot: 65535

	Method: get_displayname:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x055EBEC0
		Ram Offset 0x1855ed0c0
		Virtual Method Slot: 65535
