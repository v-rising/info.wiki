Type: vx_evt_aux_audio_properties_t:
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
		File Offset 0x034B1770
		Ram Offset 0x1834b2970
		Virtual Method Slot: 1

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x034B1700
		Ram Offset 0x1834b2900
		Virtual Method Slot: 4

	Method: Dispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x034B1570
		Ram Offset 0x1834b2770
		Virtual Method Slot: 5

		Parameter 0:
			Name: disposing
			Type: System.Boolean
			Default Value: 
	Method: get_mic_energy:
		Accessibility: Public
		Return Type: System.Double
		File Offset 0x034B17E0
		Ram Offset 0x1834b29e0
		Virtual Method Slot: 65535

	Method: get_speaker_energy:
		Accessibility: Public
		Return Type: System.Double
		File Offset 0x034B18A0
		Ram Offset 0x1834b2aa0
		Virtual Method Slot: 65535
