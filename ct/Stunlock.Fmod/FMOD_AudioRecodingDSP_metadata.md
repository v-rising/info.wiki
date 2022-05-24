Type: Stunlock.Fmod.FMOD_AudioRecodingDSP:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		Stunlock.Fmod.FMOD_AudioRecodingDSP/OnAudioDataRawFunc
		Stunlock.Fmod.FMOD_AudioRecodingDSP/OnAudioDataCallback

	Static Field: OnAudioDataRaw
		Type: Stunlock.Fmod.FMOD_AudioRecodingDSP/OnAudioDataRawFunc
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: OnAudioData
		Type: Stunlock.Fmod.FMOD_AudioRecodingDSP/OnAudioDataCallback
		Offset in Defining Type: 0x8
		Has Default: False

	Static Field: _AudioBuffer
		Type: System.Single[]
		Offset in Defining Type: 0x10
		Has Default: False

	Method: CreateDSPDesc:
		Accessibility: Public
		Return Type: FMOD.DSP_DESCRIPTION
		File Offset 0x02FF3560
		Ram Offset 0x182ff4760
		Virtual Method Slot: 65535

		Parameter 0:
			Name: version
			Type: System.UInt32
			Default Value: 
	Method: ReadAudioData:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FF3740
		Ram Offset 0x182ff4940
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dsp_state
			Type: FMOD.DSP_STATE
			Default Value: 
		Parameter 1:
			Name: inbuffer
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outbuffer
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: length
			Type: System.UInt32
			Default Value: 
		Parameter 4:
			Name: inchannels
			Type: System.Int32
			Default Value: 
		Parameter 5:
			Name: outchannels
			Type: System.Int32
			Default Value: 
	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535
