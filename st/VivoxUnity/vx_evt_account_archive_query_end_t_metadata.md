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
		File Offset 0x0198F400
		Ram Offset 0x181990000
		Virtual Method Slot: 1

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0198F200
		Ram Offset 0x18198fe00
		Virtual Method Slot: 4

	Method: Dispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0198F270
		Ram Offset 0x18198fe70
		Virtual Method Slot: 5

		Parameter 0:
			Name: disposing
			Type: System.Boolean
			Default Value: 
	Method: get_account_handle:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0198F470
		Ram Offset 0x181990070
		Virtual Method Slot: 65535

	Method: get_query_id:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0198F890
		Ram Offset 0x181990490
		Virtual Method Slot: 65535

	Method: get_return_code:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0198F970
		Ram Offset 0x181990570
		Virtual Method Slot: 65535

	Method: get_status_code:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0198FA30
		Ram Offset 0x181990630
		Virtual Method Slot: 65535

	Method: get_first_id:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0198F610
		Ram Offset 0x181990210
		Virtual Method Slot: 65535

	Method: get_last_id:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0198F7B0
		Ram Offset 0x1819903b0
		Virtual Method Slot: 65535

	Method: get_first_index:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x0198F6F0
		Ram Offset 0x1819902f0
		Virtual Method Slot: 65535

	Method: get_count:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x0198F550
		Ram Offset 0x181990150
		Virtual Method Slot: 65535
