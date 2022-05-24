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
		File Offset 0x055ED0E0
		Ram Offset 0x1855ee2e0
		Virtual Method Slot: 1

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x055ECF50
		Ram Offset 0x1855ee150
		Virtual Method Slot: 4

	Method: Dispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x055ECFC0
		Ram Offset 0x1855ee1c0
		Virtual Method Slot: 5

		Parameter 0:
			Name: disposing
			Type: System.Boolean
			Default Value: 
	Method: get_account_handle:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x055ED150
		Ram Offset 0x1855ee350
		Virtual Method Slot: 65535

	Method: get_from_uri:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x055ED310
		Ram Offset 0x1855ee510
		Virtual Method Slot: 65535

	Method: get_message_body:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x055ED3F0
		Ram Offset 0x1855ee5f0
		Virtual Method Slot: 65535

	Method: get_language:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x055ED380
		Ram Offset 0x1855ee580
		Virtual Method Slot: 65535

	Method: get_application_stanza_namespace:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x055ED230
		Ram Offset 0x1855ee430
		Virtual Method Slot: 65535

	Method: get_application_stanza_body:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x055ED1C0
		Ram Offset 0x1855ee3c0
		Virtual Method Slot: 65535

	Method: get_from_displayname:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x055ED2A0
		Ram Offset 0x1855ee4a0
		Virtual Method Slot: 65535
