Type: vx_req_session_set_participant_mute_for_me_t:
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
		File Offset 0x03D073B0
		Ram Offset 0x183d07fb0
		Virtual Method Slot: 1

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03D07220
		Ram Offset 0x183d07e20
		Virtual Method Slot: 4

	Method: Dispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03D07290
		Ram Offset 0x183d07e90
		Virtual Method Slot: 5

		Parameter 0:
			Name: disposing
			Type: System.Boolean
			Default Value: 
	Method: get_base_:
		Accessibility: Public
		Return Type: vx_req_base_t
		File Offset 0x03D074C0
		Ram Offset 0x183d080c0
		Virtual Method Slot: 65535

	Method: set_session_handle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03D076D0
		Ram Offset 0x183d082d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_participant_uri:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03D07650
		Ram Offset 0x183d08250
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_mute:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03D075D0
		Ram Offset 0x183d081d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03D07420
		Ram Offset 0x183d08020
		Virtual Method Slot: 65535
