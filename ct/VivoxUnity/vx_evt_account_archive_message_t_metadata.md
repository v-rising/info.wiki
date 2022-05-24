Type: vx_evt_account_archive_message_t:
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
		File Offset 0x034AFB50
		Ram Offset 0x1834b0d50
		Virtual Method Slot: 1

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x034AF950
		Ram Offset 0x1834b0b50
		Virtual Method Slot: 4

	Method: Dispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x034AF9C0
		Ram Offset 0x1834b0bc0
		Virtual Method Slot: 5

		Parameter 0:
			Name: disposing
			Type: System.Boolean
			Default Value: 
	Method: get_account_handle:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x034AFBC0
		Ram Offset 0x1834b0dc0
		Virtual Method Slot: 65535

	Method: get_query_id:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x034B01C0
		Ram Offset 0x1834b13c0
		Virtual Method Slot: 65535

	Method: get_time_stamp:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x034B02A0
		Ram Offset 0x1834b14a0
		Virtual Method Slot: 65535

	Method: get_channel_uri:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x034AFCA0
		Ram Offset 0x1834b0ea0
		Virtual Method Slot: 65535

	Method: get_participant_uri:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x034B00E0
		Ram Offset 0x1834b12e0
		Virtual Method Slot: 65535

	Method: get_is_inbound:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x034AFD80
		Ram Offset 0x1834b0f80
		Virtual Method Slot: 65535

	Method: get_message_body:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x034AFF20
		Ram Offset 0x1834b1120
		Virtual Method Slot: 65535

	Method: get_message_id:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x034B0000
		Ram Offset 0x1834b1200
		Virtual Method Slot: 65535

	Method: get_language:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x034AFE40
		Ram Offset 0x1834b1040
		Virtual Method Slot: 65535
