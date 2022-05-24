Type: vx_evt_buddy_presence_t:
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
		File Offset 0x034B55D0
		Ram Offset 0x1834b67d0
		Virtual Method Slot: 1

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x034B53D0
		Ram Offset 0x1834b65d0
		Virtual Method Slot: 4

	Method: Dispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x034B5440
		Ram Offset 0x1834b6640
		Virtual Method Slot: 5

		Parameter 0:
			Name: disposing
			Type: System.Boolean
			Default Value: 
	Method: get_account_handle:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x034B5640
		Ram Offset 0x1834b6840
		Virtual Method Slot: 65535

	Method: get_buddy_uri:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x034B5720
		Ram Offset 0x1834b6920
		Virtual Method Slot: 65535

	Method: get_presence:
		Accessibility: Public
		Return Type: vx_buddy_presence_state
		File Offset 0x034B59C0
		Ram Offset 0x1834b6bc0
		Virtual Method Slot: 65535

	Method: get_custom_message:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x034B5800
		Ram Offset 0x1834b6a00
		Virtual Method Slot: 65535

	Method: get_displayname:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x034B58E0
		Ram Offset 0x1834b6ae0
		Virtual Method Slot: 65535
