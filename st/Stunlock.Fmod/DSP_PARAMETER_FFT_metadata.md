Type: FMOD.DSP_PARAMETER_FFT:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: length
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: numchannels
		Type: System.Int32
		Offset in Defining Type: 0x4
		Has Default: False

	Field: spectrum_internal
		Type: System.IntPtr[]
		Offset in Defining Type: 0x8
		Has Default: False

	Method: get_spectrum:
		Accessibility: Public
		Return Type: System.Single[][]
		File Offset 0x015CC2A0
		Ram Offset 0x1815ccea0
		Virtual Method Slot: 65535

	Method: getSpectrum:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x015CC1D0
		Ram Offset 0x1815ccdd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: buffer
			Type: System.Single[][]
			Default Value: 
	Method: getSpectrum:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x015CC0C0
		Ram Offset 0x1815cccc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: buffer
			Type: System.Single[]
			Default Value: 