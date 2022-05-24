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
		File Offset 0x055EA300
		Ram Offset 0x1855eb500
		Virtual Method Slot: 1

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x055EA290
		Ram Offset 0x1855eb490
		Virtual Method Slot: 4

	Method: Dispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x055EA170
		Ram Offset 0x1855eb370
		Virtual Method Slot: 5

		Parameter 0:
			Name: disposing
			Type: System.Boolean
			Default Value: 
	Method: get_session_handle:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x055EA4C0
		Ram Offset 0x1855eb6c0
		Virtual Method Slot: 65535

	Method: get_participant_uri:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x055EA450
		Ram Offset 0x1855eb650
		Virtual Method Slot: 65535

	Method: get_displayname:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x055EA370
		Ram Offset 0x1855eb570
		Virtual Method Slot: 65535

	Method: get_is_current_user:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x055EA3E0
		Ram Offset 0x1855eb5e0
		Virtual Method Slot: 65535
