Type: vx_evt_participant_added_t:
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
		File Offset 0x03CFF4F0
		Ram Offset 0x183d000f0
		Virtual Method Slot: 1

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03CFF480
		Ram Offset 0x183d00080
		Virtual Method Slot: 4

	Method: Dispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03CFF360
		Ram Offset 0x183cfff60
		Virtual Method Slot: 5

		Parameter 0:
			Name: disposing
			Type: System.Boolean
			Default Value: 
	Method: get_session_handle:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03CFF6B0
		Ram Offset 0x183d002b0
		Virtual Method Slot: 65535

	Method: get_participant_uri:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03CFF640
		Ram Offset 0x183d00240
		Virtual Method Slot: 65535

	Method: get_displayname:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03CFF560
		Ram Offset 0x183d00160
		Virtual Method Slot: 65535

	Method: get_is_current_user:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03CFF5D0
		Ram Offset 0x183d001d0
		Virtual Method Slot: 65535
