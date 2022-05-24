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
		File Offset 0x04A965F0
		Ram Offset 0x184a971f0
		Virtual Method Slot: 65535

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04A95670
		Ram Offset 0x184a96270
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04A95760
		Ram Offset 0x184a96360
		Virtual Method Slot: 13

	Method: StartVideoEncoding:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A95DB0
		Ram Offset 0x184a969b0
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
		File Offset 0x04A96360
		Ram Offset 0x184a96f60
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
		File Offset 0x04A951B0
		Ram Offset 0x184a95db0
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
		File Offset 0x04A95500
		Ram Offset 0x184a96100
		Virtual Method Slot: 65535

		Parameter 0:
			Name: texture
			Type: UnityEngine.Texture2D
			Default Value: 
	Method: SampleAudio:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04A95C70
		Ram Offset 0x184a96870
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
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: <OnCreate>b__9_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A965B0
		Ram Offset 0x184a971b0
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 4
