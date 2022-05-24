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
		File Offset 0x019905F0
		Ram Offset 0x1819911f0
		Virtual Method Slot: 1

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01990580
		Ram Offset 0x181991180
		Virtual Method Slot: 4

	Method: Dispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x019903F0
		Ram Offset 0x181990ff0
		Virtual Method Slot: 5

		Parameter 0:
			Name: disposing
			Type: System.Boolean
			Default Value: 
	Method: get_mic_energy:
		Accessibility: Public
		Return Type: System.Double
		File Offset 0x01990660
		Ram Offset 0x181991260
		Virtual Method Slot: 65535

	Method: get_speaker_energy:
		Accessibility: Public
		Return Type: System.Double
		File Offset 0x01990720
		Ram Offset 0x181991320
		Virtual Method Slot: 65535
