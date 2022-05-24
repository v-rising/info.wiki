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
		File Offset 0x03CFEF70
		Ram Offset 0x183cffb70
		Virtual Method Slot: 1

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03CFEF00
		Ram Offset 0x183cffb00
		Virtual Method Slot: 4

	Method: Dispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03CFEDE0
		Ram Offset 0x183cff9e0
		Virtual Method Slot: 5

		Parameter 0:
			Name: disposing
			Type: System.Boolean
			Default Value: 
	Method: get_session_handle:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03CFF2F0
		Ram Offset 0x183cffef0
		Virtual Method Slot: 65535

	Method: get_participant_uri:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03CFF280
		Ram Offset 0x183cffe80
		Virtual Method Slot: 65535

	Method: get_message_body:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03CFF1A0
		Ram Offset 0x183cffda0
		Virtual Method Slot: 65535

	Method: get_participant_displayname:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03CFF210
		Ram Offset 0x183cffe10
		Virtual Method Slot: 65535

	Method: get_is_current_user:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03CFF0C0
		Ram Offset 0x183cffcc0
		Virtual Method Slot: 65535

	Method: get_language:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03CFF130
		Ram Offset 0x183cffd30
		Virtual Method Slot: 65535

	Method: get_application_stanza_namespace:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03CFF050
		Ram Offset 0x183cffc50
		Virtual Method Slot: 65535

	Method: get_application_stanza_body:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03CFEFE0
		Ram Offset 0x183cffbe0
		Virtual Method Slot: 65535
