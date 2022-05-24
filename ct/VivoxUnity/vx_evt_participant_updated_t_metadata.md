Type: vx_evt_participant_updated_t:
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
		File Offset 0x055EA9A0
		Ram Offset 0x1855ebba0
		Virtual Method Slot: 1

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x055EA930
		Ram Offset 0x1855ebb30
		Virtual Method Slot: 4

	Method: Dispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x055EA810
		Ram Offset 0x1855eba10
		Virtual Method Slot: 5

		Parameter 0:
			Name: disposing
			Type: System.Boolean
			Default Value: 
	Method: get_session_handle:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x055EAD90
		Ram Offset 0x1855ebf90
		Virtual Method Slot: 65535

	Method: get_participant_uri:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x055EAD20
		Ram Offset 0x1855ebf20
		Virtual Method Slot: 65535

	Method: get_is_moderator_muted:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x055EABD0
		Ram Offset 0x1855ebdd0
		Virtual Method Slot: 65535

	Method: get_is_speaking:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x055EACB0
		Ram Offset 0x1855ebeb0
		Virtual Method Slot: 65535

	Method: get_volume:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x055EAE00
		Ram Offset 0x1855ec000
		Virtual Method Slot: 65535

	Method: get_energy:
		Accessibility: Public
		Return Type: System.Double
		File Offset 0x055EAA80
		Ram Offset 0x1855ebc80
		Virtual Method Slot: 65535

	Method: get_active_media:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x055EAA10
		Ram Offset 0x1855ebc10
		Virtual Method Slot: 65535

	Method: get_is_muted_for_me:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x055EAC40
		Ram Offset 0x1855ebe40
		Virtual Method Slot: 65535

	Method: get_has_unavailable_capture_device:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x055EAAF0
		Ram Offset 0x1855ebcf0
		Virtual Method Slot: 65535

	Method: get_has_unavailable_render_device:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x055EAB60
		Ram Offset 0x1855ebd60
		Virtual Method Slot: 65535
