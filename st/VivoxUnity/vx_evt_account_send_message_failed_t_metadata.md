Type: vx_evt_account_send_message_failed_t:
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
		File Offset 0x01990100
		Ram Offset 0x181990d00
		Virtual Method Slot: 1

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01990090
		Ram Offset 0x181990c90
		Virtual Method Slot: 4

	Method: Dispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0198FF00
		Ram Offset 0x181990b00
		Virtual Method Slot: 5

		Parameter 0:
			Name: disposing
			Type: System.Boolean
			Default Value: 
	Method: get_account_handle:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x01990170
		Ram Offset 0x181990d70
		Virtual Method Slot: 65535

	Method: get_request_id:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x01990250
		Ram Offset 0x181990e50
		Virtual Method Slot: 65535

	Method: get_status_code:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01990330
		Ram Offset 0x181990f30
		Virtual Method Slot: 65535
