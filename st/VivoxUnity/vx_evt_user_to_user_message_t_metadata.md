Type: vx_evt_user_to_user_message_t:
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
		File Offset 0x03D022D0
		Ram Offset 0x183d02ed0
		Virtual Method Slot: 1

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03D02140
		Ram Offset 0x183d02d40
		Virtual Method Slot: 4

	Method: Dispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03D021B0
		Ram Offset 0x183d02db0
		Virtual Method Slot: 5

		Parameter 0:
			Name: disposing
			Type: System.Boolean
			Default Value: 
	Method: get_account_handle:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03D02340
		Ram Offset 0x183d02f40
		Virtual Method Slot: 65535

	Method: get_from_uri:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03D02500
		Ram Offset 0x183d03100
		Virtual Method Slot: 65535

	Method: get_message_body:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03D025E0
		Ram Offset 0x183d031e0
		Virtual Method Slot: 65535

	Method: get_language:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03D02570
		Ram Offset 0x183d03170
		Virtual Method Slot: 65535

	Method: get_application_stanza_namespace:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03D02420
		Ram Offset 0x183d03020
		Virtual Method Slot: 65535

	Method: get_application_stanza_body:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03D023B0
		Ram Offset 0x183d02fb0
		Virtual Method Slot: 65535

	Method: get_from_displayname:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03D02490
		Ram Offset 0x183d03090
		Virtual Method Slot: 65535
