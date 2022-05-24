Type: vx_evt_account_archive_query_end_t:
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
		File Offset 0x034B0580
		Ram Offset 0x1834b1780
		Virtual Method Slot: 1

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x034B0380
		Ram Offset 0x1834b1580
		Virtual Method Slot: 4

	Method: Dispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x034B03F0
		Ram Offset 0x1834b15f0
		Virtual Method Slot: 5

		Parameter 0:
			Name: disposing
			Type: System.Boolean
			Default Value: 
	Method: get_account_handle:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x034B05F0
		Ram Offset 0x1834b17f0
		Virtual Method Slot: 65535

	Method: get_query_id:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x034B0A10
		Ram Offset 0x1834b1c10
		Virtual Method Slot: 65535

	Method: get_return_code:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x034B0AF0
		Ram Offset 0x1834b1cf0
		Virtual Method Slot: 65535

	Method: get_status_code:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x034B0BB0
		Ram Offset 0x1834b1db0
		Virtual Method Slot: 65535

	Method: get_first_id:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x034B0790
		Ram Offset 0x1834b1990
		Virtual Method Slot: 65535

	Method: get_last_id:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x034B0930
		Ram Offset 0x1834b1b30
		Virtual Method Slot: 65535

	Method: get_first_index:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x034B0870
		Ram Offset 0x1834b1a70
		Virtual Method Slot: 65535

	Method: get_count:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x034B06D0
		Ram Offset 0x1834b18d0
		Virtual Method Slot: 65535
