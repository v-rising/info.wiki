Type: ProjectM.VideoRecordingSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.VideoRecordingSystem/<>c

	Field: _FramesToEncode
		Type: System.Int32
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _EncodedFrames
		Type: System.Int32
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: _EncodingTimer
		Type: System.Diagnostics.Stopwatch
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _DefaultOutputMode
		Type: FMOD.OUTPUTTYPE
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _StudioManagerSystem
		Type: ProjectM.Audio.StudioManagerSystem
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _OriginalResolution
		Type: Unity.Mathematics.int2
		Offset in Defining Type: 0x38
		Has Default: False

	Field: EncodingFinished
		Type: ProjectM.EncodingFinishedFunc
		Offset in Defining Type: 0x40
		Has Default: False

	Method: get_IsEncodingVideo:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x026E76C0
		Ram Offset 0x1826e88c0
		Virtual Method Slot: 65535

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x026E6740
		Ram Offset 0x1826e7940
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x026E6830
		Ram Offset 0x1826e7a30
		Virtual Method Slot: 13

	Method: StartVideoEncoding:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x026E6E80
		Ram Offset 0x1826e8080
		Virtual Method Slot: 65535

		Parameter 0:
			Name: settings
			Type: ProjectM.VideoRecordingUtility/EncodingSettings
			Default Value: 
		Parameter 1:
			Name: videoLength
			Type: System.Single
			Default Value: 0
	Method: StopVideoEncoding:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x026E7430
		Ram Offset 0x1826e8630
		Virtual Method Slot: 65535

		Parameter 0:
			Name: successfull
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: aborted
			Type: System.Boolean
			Default Value: 
	Method: GetAudioSetup:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x026E6280
		Ram Offset 0x1826e7480
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channels
			Type: System.UInt32
			Default Value: 
		Parameter 1:
			Name: sampleRate
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: dspBufferSize
			Type: System.UInt32
			Default Value: 
	Method: HandleFrameRecorded:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x026E65D0
		Ram Offset 0x1826e77d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: texture
			Type: UnityEngine.Texture2D
			Default Value: 
	Method: SampleAudio:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x026E6D40
		Ram Offset 0x1826e7f40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: buffer
			Type: System.Single[]
			Default Value: 
		Parameter 1:
			Name: channels
			Type: System.Int32
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: <OnCreate>b__9_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x026E7680
		Ram Offset 0x1826e8880
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 4
