Type: vx_evt_transcribed_message_t:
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
		File Offset 0x03D01590
		Ram Offset 0x183d02190
		Virtual Method Slot: 1

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03D01520
		Ram Offset 0x183d02120
		Virtual Method Slot: 4

	Method: Dispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03D01400
		Ram Offset 0x183d02000
		Virtual Method Slot: 5

		Parameter 0:
			Name: disposing
			Type: System.Boolean
			Default Value: 
	Method: get_session_handle:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03D017C0
		Ram Offset 0x183d023c0
		Virtual Method Slot: 65535

	Method: get_participant_uri:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03D01750
		Ram Offset 0x183d02350
		Virtual Method Slot: 65535

	Method: get_text:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03D01830
		Ram Offset 0x183d02430
		Virtual Method Slot: 65535

	Method: get_language:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03D01670
		Ram Offset 0x183d02270
		Virtual Method Slot: 65535

	Method: get_is_current_user:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03D01600
		Ram Offset 0x183d02200
		Virtual Method Slot: 65535

	Method: get_participant_displayname:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03D016E0
		Ram Offset 0x183d022e0
		Virtual Method Slot: 65535
