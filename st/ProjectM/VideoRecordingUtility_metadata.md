Type: ProjectM.VideoRecordingUtility:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		ProjectM.VideoRecordingUtility/EncodingSettings
		ProjectM.VideoRecordingUtility/AudioSetup
		ProjectM.VideoRecordingUtility/IntoCodes
		ProjectM.VideoRecordingUtility/ErrorCodes
		ProjectM.VideoRecordingUtility/FrameData
		ProjectM.VideoRecordingUtility/AudioData
		ProjectM.VideoRecordingUtility/OnCameraRenderCallback
		ProjectM.VideoRecordingUtility/OnAudioDataCallback

	Static Field: KB
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1000

	Static Field: MB
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1000000

	Static Field: Video_Uncompressed_Bitrate
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 145000000

	Static Field: Video_Very_High_Bitrate
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 50000000

	Static Field: Video_High_Bitrate
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 20000000

	Static Field: Video_Medium_Bitrate
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 8000000

	Static Field: Video_Low_Bitrate
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2000000

	Static Field: Audio_High_Bitrate
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 192000

	Static Field: Audio_Medium_Bitrate
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 128000

	Static Field: Audio_Low_Bitrate
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 64000

	Static Field: _Recording
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: _OnlyVideo
		Type: System.Boolean
		Offset in Defining Type: 0x1
		Has Default: False

	Static Field: _NextEncodeTime
		Type: System.Single
		Offset in Defining Type: 0x4
		Has Default: False

	Static Field: _Framerate
		Type: System.Int32
		Offset in Defining Type: 0x8
		Has Default: False

	Static Field: _TheadSafeStop
		Type: System.Boolean
		Offset in Defining Type: 0xC
		Has Default: False

	Static Field: _WaitingForFrameEncode
		Type: System.Boolean
		Offset in Defining Type: 0xD
		Has Default: False

	Static Field: _EncodeVideoNext
		Type: System.Boolean
		Offset in Defining Type: 0xE
		Has Default: False

	Static Field: _AudioChannels
		Type: System.UInt32
		Offset in Defining Type: 0x10
		Has Default: False

	Static Field: _AudioBufferSize
		Type: System.UInt32
		Offset in Defining Type: 0x14
		Has Default: False

	Static Field: _AudioSamplesRate
		Type: System.Int32
		Offset in Defining Type: 0x18
		Has Default: False

	Static Field: _Realtime
		Type: System.Boolean
		Offset in Defining Type: 0x1C
		Has Default: False

	Static Field: _Thread
		Type: System.Threading.Thread
		Offset in Defining Type: 0x20
		Has Default: False

	Static Field: _WorkerFailed
		Type: System.Boolean
		Offset in Defining Type: 0x28
		Has Default: False

	Static Field: _VideoSyncHandle
		Type: System.Threading.AutoResetEvent
		Offset in Defining Type: 0x30
		Has Default: False

	Static Field: _AudioSyncHandle
		Type: System.Threading.AutoResetEvent
		Offset in Defining Type: 0x38
		Has Default: False

	Static Field: _FrameBuffer
		Type: System.Collections.Concurrent.BlockingCollection`1<ProjectM.VideoRecordingUtility/FrameData>
		Offset in Defining Type: 0x40
		Has Default: False

	Static Field: _AudioBuffer
		Type: System.Collections.Concurrent.BlockingCollection`1<ProjectM.VideoRecordingUtility/AudioData>
		Offset in Defining Type: 0x48
		Has Default: False

	Static Field: UpdateSound
		Type: System.Action
		Offset in Defining Type: 0x50
		Has Default: False

	Method: initialize_audio_video_encoding:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x04A5EA20
		Ram Offset 0x184a5f620
		Virtual Method Slot: 65535

		Parameter 0:
			Name: width
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: height
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: frame_rate
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: video_bitrate
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: sample_rate
			Type: System.Int32
			Default Value: 
		Parameter 5:
			Name: per_frame_audio_samples
			Type: System.Int32
			Default Value: 
		Parameter 6:
			Name: audio_bitrate
			Type: System.Int32
			Default Value: 
		Parameter 7:
			Name: uncompressed
			Type: System.Boolean
			Default Value: 
		Parameter 8:
			Name: fast_compression
			Type: System.Boolean
			Default Value: 
		Parameter 9:
			Name: filename
			Type: System.IntPtr
			Default Value: 
	Method: initialize_video_only_encoding:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x04A5EC20
		Ram Offset 0x184a5f820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: width
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: height
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: frame_rate
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: video_bitrate
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: uncompressed
			Type: System.Boolean
			Default Value: 
		Parameter 5:
			Name: fast_compression
			Type: System.Boolean
			Default Value: 
		Parameter 6:
			Name: filename
			Type: System.IntPtr
			Default Value: 
	Method: initialize_audio_only_encoding:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x04A5E970
		Ram Offset 0x184a5f570
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sample_rate
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: per_frame_audio_samples
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: audio_bitrate
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: uncompressed
			Type: System.Boolean
			Default Value: 
		Parameter 4:
			Name: filename
			Type: System.IntPtr
			Default Value: 
	Method: initialize_audio_video_encoding_pre_post_media:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x04A5EB10
		Ram Offset 0x184a5f710
		Virtual Method Slot: 65535

		Parameter 0:
			Name: width
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: height
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: frame_rate
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: video_bitrate
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: sample_rate
			Type: System.Int32
			Default Value: 
		Parameter 5:
			Name: per_frame_audio_samples
			Type: System.Int32
			Default Value: 
		Parameter 6:
			Name: audio_bitrate
			Type: System.Int32
			Default Value: 
		Parameter 7:
			Name: uncompressed
			Type: System.Boolean
			Default Value: 
		Parameter 8:
			Name: fast_compression
			Type: System.Boolean
			Default Value: 
		Parameter 9:
			Name: filename
			Type: System.IntPtr
			Default Value: 
		Parameter 10:
			Name: post_media_filename
			Type: System.IntPtr
			Default Value: 
		Parameter 11:
			Name: pre_media_filename
			Type: System.IntPtr
			Default Value: 
	Method: expecting_video_next:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04A5E620
		Ram Offset 0x184a5f220
		Virtual Method Slot: 65535

	Method: write_video_frame:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x04A5ED70
		Ram Offset 0x184a5f970
		Virtual Method Slot: 65535

		Parameter 0:
			Name: rgb24Data
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: skipped_frames
			Type: System.Int32
			Default Value: 
	Method: write_audio_frame:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x04A5ECF0
		Ram Offset 0x184a5f8f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: aud_samples
			Type: System.IntPtr
			Default Value: 
	Method: finish_video_and_audio_encoding:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x04A5E700
		Ram Offset 0x184a5f300
		Virtual Method Slot: 65535

	Method: finish_video_encoding:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x04A5E770
		Ram Offset 0x184a5f370
		Virtual Method Slot: 65535

	Method: finish_audio_encoding:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x04A5E690
		Ram Offset 0x184a5f290
		Virtual Method Slot: 65535

	Method: cleanup:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A5E5B0
		Ram Offset 0x184a5f1b0
		Virtual Method Slot: 65535

	Method: get__FrameTime:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x04A5E900
		Ram Offset 0x184a5f500
		Virtual Method Slot: 65535

	Method: get_IsRecording:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04A5E8A0
		Ram Offset 0x184a5f4a0
		Virtual Method Slot: 65535

	Method: get_EncodeVideoNext:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04A5E840
		Ram Offset 0x184a5f440
		Virtual Method Slot: 65535

	Method: get_AudioBufferSize:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x04A5E7E0
		Ram Offset 0x184a5f3e0
		Virtual Method Slot: 65535

	Method: InitializeEncoding:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04A5CD80
		Ram Offset 0x184a5d980
		Virtual Method Slot: 65535

		Parameter 0:
			Name: settings
			Type: ProjectM.VideoRecordingUtility/EncodingSettings
			Default Value: 
		Parameter 1:
			Name: audioSetup
			Type: ProjectM.VideoRecordingUtility/AudioSetup
			Default Value: 
	Method: GetExtension:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04A5BE30
		Ram Offset 0x184a5ca30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: encodingSettings
			Type: ProjectM.VideoRecordingUtility/EncodingSettings
			Default Value: 
	Method: InitializeAudioVideoEncoding:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04A5C200
		Ram Offset 0x184a5ce00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: width
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: height
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: frameRate
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: videoBitrate
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: audioBitrate
			Type: System.Int32
			Default Value: 
		Parameter 5:
			Name: filename
			Type: System.String
			Default Value: 
		Parameter 6:
			Name: uncompressed
			Type: System.Boolean
			Default Value: 
		Parameter 7:
			Name: fast_compression
			Type: System.Boolean
			Default Value: 
		Parameter 8:
			Name: channels
			Type: System.UInt32
			Default Value: 
		Parameter 9:
			Name: sampleRate
			Type: System.Int32
			Default Value: 
		Parameter 10:
			Name: sampleBufferSize
			Type: System.UInt32
			Default Value: 
		Parameter 11:
			Name: preMediaFilname
			Type: System.String
			Default Value: 
		Parameter 12:
			Name: postMediaFilename
			Type: System.String
			Default Value: 
	Method: InitializeVideoOnlyEncoding:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04A5CFA0
		Ram Offset 0x184a5dba0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: width
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: height
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: frameRate
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: videoBitrate
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: filename
			Type: System.String
			Default Value: 
		Parameter 5:
			Name: uncompressed
			Type: System.Boolean
			Default Value: 
		Parameter 6:
			Name: fast_compression
			Type: System.Boolean
			Default Value: 
	Method: EncodeTexture:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04A5B0C0
		Ram Offset 0x184a5bcc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tex
			Type: UnityEngine.Texture2D
			Default Value: 
	Method: EncodeAudio:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04A5AAD0
		Ram Offset 0x184a5b6d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: audioData
			Type: System.Single[]
			Default Value: 
		Parameter 1:
			Name: channels
			Type: System.Int32
			Default Value: 
	Method: QueNonPlanarAudio:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A5D700
		Ram Offset 0x184a5e300
		Virtual Method Slot: 65535

		Parameter 0:
			Name: audioData
			Type: System.Single[]
			Default Value: 
		Parameter 1:
			Name: channels
			Type: System.Int32
			Default Value: 
	Method: QuePlanarAudio:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A5D7E0
		Ram Offset 0x184a5e3e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: audioData
			Type: System.Single[]
			Default Value: 
		Parameter 1:
			Name: channels
			Type: System.Int32
			Default Value: 
	Method: EncodeWorker:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A5B4D0
		Ram Offset 0x184a5c0d0
		Virtual Method Slot: 65535

	Method: WriteAudioVideoToEncoder:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04A5DB80
		Ram Offset 0x184a5e780
		Virtual Method Slot: 65535

	Method: EnhcodeNonPlanarAudio:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x04A5B5F0
		Ram Offset 0x184a5c1f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: audioData
			Type: ProjectM.VideoRecordingUtility/AudioData
			Default Value: 
	Method: EnhcodeNonPlanarAudio:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x04A5B770
		Ram Offset 0x184a5c370
		Virtual Method Slot: 65535

		Parameter 0:
			Name: audioData
			Type: System.Single[]
			Default Value: 
	Method: EnhcodePlanarAudio:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x0061B9F0
		Ram Offset 0x18061c5f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: audioData
			Type: ProjectM.VideoRecordingUtility/AudioData
			Default Value: 
	Method: WriteVideoToEncoder:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04A5E170
		Ram Offset 0x184a5ed70
		Virtual Method Slot: 65535

	Method: TheadSafeEncodingStop:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A5DB20
		Ram Offset 0x184a5e720
		Virtual Method Slot: 65535

	Method: FinishEncoding:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04A5BB20
		Ram Offset 0x184a5c720
		Virtual Method Slot: 65535

		Parameter 0:
			Name: onProgress
			Type: System.Action`1<System.Single>
			Default Value: 
	Method: FinishVideoEncoding:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04A5BBD0
		Ram Offset 0x184a5c7d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: onProgress
			Type: System.Action`1<System.Single>
			Default Value: 
	Method: FinishAudioVideoEncoding:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04A5B890
		Ram Offset 0x184a5c490
		Virtual Method Slot: 65535

		Parameter 0:
			Name: onProgress
			Type: System.Action`1<System.Single>
			Default Value: 
	Method: Cleanup:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A5AA30
		Ram Offset 0x184a5b630
		Virtual Method Slot: 65535

	Method: HandleError:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A5BE90
		Ram Offset 0x184a5ca90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: code
			Type: System.Int32
			Default Value: 
	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A5E3E0
		Ram Offset 0x184a5efe0
		Virtual Method Slot: 65535
