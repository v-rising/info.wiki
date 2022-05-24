Type: vx_evt_message_t:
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
		File Offset 0x055E9D80
		Ram Offset 0x1855eaf80
		Virtual Method Slot: 1

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x055E9D10
		Ram Offset 0x1855eaf10
		Virtual Method Slot: 4

	Method: Dispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x055E9BF0
		Ram Offset 0x1855eadf0
		Virtual Method Slot: 5

		Parameter 0:
			Name: disposing
			Type: System.Boolean
			Default Value: 
	Method: get_session_handle:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x055EA100
		Ram Offset 0x1855eb300
		Virtual Method Slot: 65535

	Method: get_participant_uri:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x055EA090
		Ram Offset 0x1855eb290
		Virtual Method Slot: 65535

	Method: get_message_body:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x055E9FB0
		Ram Offset 0x1855eb1b0
		Virtual Method Slot: 65535

	Method: get_participant_displayname:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x055EA020
		Ram Offset 0x1855eb220
		Virtual Method Slot: 65535

	Method: get_is_current_user:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x055E9ED0
		Ram Offset 0x1855eb0d0
		Virtual Method Slot: 65535

	Method: get_language:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x055E9F40
		Ram Offset 0x1855eb140
		Virtual Method Slot: 65535

	Method: get_application_stanza_namespace:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x055E9E60
		Ram Offset 0x1855eb060
		Virtual Method Slot: 65535

	Method: get_application_stanza_body:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x055E9DF0
		Ram Offset 0x1855eaff0
		Virtual Method Slot: 65535
