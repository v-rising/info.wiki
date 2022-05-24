Type: vx_evt_session_archive_query_end_t:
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
		File Offset 0x055EB580
		Ram Offset 0x1855ec780
		Virtual Method Slot: 1

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x055EB510
		Ram Offset 0x1855ec710
		Virtual Method Slot: 4

	Method: Dispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x055EB3F0
		Ram Offset 0x1855ec5f0
		Virtual Method Slot: 5

		Parameter 0:
			Name: disposing
			Type: System.Boolean
			Default Value: 
	Method: get_session_handle:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x055EB890
		Ram Offset 0x1855eca90
		Virtual Method Slot: 65535

	Method: get_query_id:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x055EB7B0
		Ram Offset 0x1855ec9b0
		Virtual Method Slot: 65535

	Method: get_return_code:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x055EB820
		Ram Offset 0x1855eca20
		Virtual Method Slot: 65535

	Method: get_status_code:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x055EB900
		Ram Offset 0x1855ecb00
		Virtual Method Slot: 65535

	Method: get_first_id:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x055EB660
		Ram Offset 0x1855ec860
		Virtual Method Slot: 65535

	Method: get_last_id:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x055EB740
		Ram Offset 0x1855ec940
		Virtual Method Slot: 65535

	Method: get_first_index:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x055EB6D0
		Ram Offset 0x1855ec8d0
		Virtual Method Slot: 65535

	Method: get_count:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x055EB5F0
		Ram Offset 0x1855ec7f0
		Virtual Method Slot: 65535
