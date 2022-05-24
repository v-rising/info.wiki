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
		File Offset 0x055EB000
		Ram Offset 0x1855ec200
		Virtual Method Slot: 1

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x055EAF90
		Ram Offset 0x1855ec190
		Virtual Method Slot: 4

	Method: Dispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x055EAE70
		Ram Offset 0x1855ec070
		Virtual Method Slot: 5

		Parameter 0:
			Name: disposing
			Type: System.Boolean
			Default Value: 
	Method: get_session_handle:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x055EB310
		Ram Offset 0x1855ec510
		Virtual Method Slot: 65535

	Method: get_query_id:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x055EB2A0
		Ram Offset 0x1855ec4a0
		Virtual Method Slot: 65535

	Method: get_time_stamp:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x055EB380
		Ram Offset 0x1855ec580
		Virtual Method Slot: 65535

	Method: get_participant_uri:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x055EB230
		Ram Offset 0x1855ec430
		Virtual Method Slot: 65535

	Method: get_message_body:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x055EB150
		Ram Offset 0x1855ec350
		Virtual Method Slot: 65535

	Method: get_message_id:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x055EB1C0
		Ram Offset 0x1855ec3c0
		Virtual Method Slot: 65535

	Method: get_is_current_user:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x055EB070
		Ram Offset 0x1855ec270
		Virtual Method Slot: 65535

	Method: get_language:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x055EB0E0
		Ram Offset 0x1855ec2e0
		Virtual Method Slot: 65535
