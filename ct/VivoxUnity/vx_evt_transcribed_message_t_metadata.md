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
		File Offset 0x055EC3A0
		Ram Offset 0x1855ed5a0
		Virtual Method Slot: 1

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x055EC330
		Ram Offset 0x1855ed530
		Virtual Method Slot: 4

	Method: Dispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x055EC210
		Ram Offset 0x1855ed410
		Virtual Method Slot: 5

		Parameter 0:
			Name: disposing
			Type: System.Boolean
			Default Value: 
	Method: get_session_handle:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x055EC5D0
		Ram Offset 0x1855ed7d0
		Virtual Method Slot: 65535

	Method: get_participant_uri:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x055EC560
		Ram Offset 0x1855ed760
		Virtual Method Slot: 65535

	Method: get_text:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x055EC640
		Ram Offset 0x1855ed840
		Virtual Method Slot: 65535

	Method: get_language:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x055EC480
		Ram Offset 0x1855ed680
		Virtual Method Slot: 65535

	Method: get_is_current_user:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x055EC410
		Ram Offset 0x1855ed610
		Virtual Method Slot: 65535

	Method: get_participant_displayname:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x055EC4F0
		Ram Offset 0x1855ed6f0
		Virtual Method Slot: 65535
