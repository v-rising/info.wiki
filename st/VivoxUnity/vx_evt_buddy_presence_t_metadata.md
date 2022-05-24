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
		File Offset 0x01994450
		Ram Offset 0x181995050
		Virtual Method Slot: 1

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01994250
		Ram Offset 0x181994e50
		Virtual Method Slot: 4

	Method: Dispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x019942C0
		Ram Offset 0x181994ec0
		Virtual Method Slot: 5

		Parameter 0:
			Name: disposing
			Type: System.Boolean
			Default Value: 
	Method: get_account_handle:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x019944C0
		Ram Offset 0x1819950c0
		Virtual Method Slot: 65535

	Method: get_buddy_uri:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x019945A0
		Ram Offset 0x1819951a0
		Virtual Method Slot: 65535

	Method: get_presence:
		Accessibility: Public
		Return Type: vx_buddy_presence_state
		File Offset 0x01994840
		Ram Offset 0x181995440
		Virtual Method Slot: 65535

	Method: get_custom_message:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x01994680
		Ram Offset 0x181995280
		Virtual Method Slot: 65535

	Method: get_displayname:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x01994760
		Ram Offset 0x181995360
		Virtual Method Slot: 65535
