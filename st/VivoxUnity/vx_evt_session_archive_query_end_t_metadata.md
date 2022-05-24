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
		File Offset 0x03D00770
		Ram Offset 0x183d01370
		Virtual Method Slot: 1

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03D00700
		Ram Offset 0x183d01300
		Virtual Method Slot: 4

	Method: Dispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03D005E0
		Ram Offset 0x183d011e0
		Virtual Method Slot: 5

		Parameter 0:
			Name: disposing
			Type: System.Boolean
			Default Value: 
	Method: get_session_handle:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03D00A80
		Ram Offset 0x183d01680
		Virtual Method Slot: 65535

	Method: get_query_id:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03D009A0
		Ram Offset 0x183d015a0
		Virtual Method Slot: 65535

	Method: get_return_code:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03D00A10
		Ram Offset 0x183d01610
		Virtual Method Slot: 65535

	Method: get_status_code:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03D00AF0
		Ram Offset 0x183d016f0
		Virtual Method Slot: 65535

	Method: get_first_id:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03D00850
		Ram Offset 0x183d01450
		Virtual Method Slot: 65535

	Method: get_last_id:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03D00930
		Ram Offset 0x183d01530
		Virtual Method Slot: 65535

	Method: get_first_index:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x03D008C0
		Ram Offset 0x183d014c0
		Virtual Method Slot: 65535

	Method: get_count:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x03D007E0
		Ram Offset 0x183d013e0
		Virtual Method Slot: 65535
