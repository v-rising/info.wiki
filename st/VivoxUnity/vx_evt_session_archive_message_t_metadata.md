Type: vx_evt_session_archive_message_t:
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
		File Offset 0x03D001F0
		Ram Offset 0x183d00df0
		Virtual Method Slot: 1

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03D00180
		Ram Offset 0x183d00d80
		Virtual Method Slot: 4

	Method: Dispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03D00060
		Ram Offset 0x183d00c60
		Virtual Method Slot: 5

		Parameter 0:
			Name: disposing
			Type: System.Boolean
			Default Value: 
	Method: get_session_handle:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03D00500
		Ram Offset 0x183d01100
		Virtual Method Slot: 65535

	Method: get_query_id:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03D00490
		Ram Offset 0x183d01090
		Virtual Method Slot: 65535

	Method: get_time_stamp:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03D00570
		Ram Offset 0x183d01170
		Virtual Method Slot: 65535

	Method: get_participant_uri:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03D00420
		Ram Offset 0x183d01020
		Virtual Method Slot: 65535

	Method: get_message_body:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03D00340
		Ram Offset 0x183d00f40
		Virtual Method Slot: 65535

	Method: get_message_id:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03D003B0
		Ram Offset 0x183d00fb0
		Virtual Method Slot: 65535

	Method: get_is_current_user:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03D00260
		Ram Offset 0x183d00e60
		Virtual Method Slot: 65535

	Method: get_language:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03D002D0
		Ram Offset 0x183d00ed0
		Virtual Method Slot: 65535
