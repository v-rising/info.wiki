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
		File Offset 0x0198E9D0
		Ram Offset 0x18198f5d0
		Virtual Method Slot: 1

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0198E7D0
		Ram Offset 0x18198f3d0
		Virtual Method Slot: 4

	Method: Dispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0198E840
		Ram Offset 0x18198f440
		Virtual Method Slot: 5

		Parameter 0:
			Name: disposing
			Type: System.Boolean
			Default Value: 
	Method: get_account_handle:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0198EA40
		Ram Offset 0x18198f640
		Virtual Method Slot: 65535

	Method: get_query_id:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0198F040
		Ram Offset 0x18198fc40
		Virtual Method Slot: 65535

	Method: get_time_stamp:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0198F120
		Ram Offset 0x18198fd20
		Virtual Method Slot: 65535

	Method: get_channel_uri:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0198EB20
		Ram Offset 0x18198f720
		Virtual Method Slot: 65535

	Method: get_participant_uri:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0198EF60
		Ram Offset 0x18198fb60
		Virtual Method Slot: 65535

	Method: get_is_inbound:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0198EC00
		Ram Offset 0x18198f800
		Virtual Method Slot: 65535

	Method: get_message_body:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0198EDA0
		Ram Offset 0x18198f9a0
		Virtual Method Slot: 65535

	Method: get_message_id:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0198EE80
		Ram Offset 0x18198fa80
		Virtual Method Slot: 65535

	Method: get_language:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0198ECC0
		Ram Offset 0x18198f8c0
		Virtual Method Slot: 65535
