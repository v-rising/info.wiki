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
		File Offset 0x03CFFB90
		Ram Offset 0x183d00790
		Virtual Method Slot: 1

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03CFFB20
		Ram Offset 0x183d00720
		Virtual Method Slot: 4

	Method: Dispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03CFFA00
		Ram Offset 0x183d00600
		Virtual Method Slot: 5

		Parameter 0:
			Name: disposing
			Type: System.Boolean
			Default Value: 
	Method: get_session_handle:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03CFFF80
		Ram Offset 0x183d00b80
		Virtual Method Slot: 65535

	Method: get_participant_uri:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03CFFF10
		Ram Offset 0x183d00b10
		Virtual Method Slot: 65535

	Method: get_is_moderator_muted:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03CFFDC0
		Ram Offset 0x183d009c0
		Virtual Method Slot: 65535

	Method: get_is_speaking:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03CFFEA0
		Ram Offset 0x183d00aa0
		Virtual Method Slot: 65535

	Method: get_volume:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03CFFFF0
		Ram Offset 0x183d00bf0
		Virtual Method Slot: 65535

	Method: get_energy:
		Accessibility: Public
		Return Type: System.Double
		File Offset 0x03CFFC70
		Ram Offset 0x183d00870
		Virtual Method Slot: 65535

	Method: get_active_media:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03CFFC00
		Ram Offset 0x183d00800
		Virtual Method Slot: 65535

	Method: get_is_muted_for_me:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03CFFE30
		Ram Offset 0x183d00a30
		Virtual Method Slot: 65535

	Method: get_has_unavailable_capture_device:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03CFFCE0
		Ram Offset 0x183d008e0
		Virtual Method Slot: 65535

	Method: get_has_unavailable_render_device:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03CFFD50
		Ram Offset 0x183d00950
		Virtual Method Slot: 65535
