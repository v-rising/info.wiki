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
		File Offset 0x027166D0
		Ram Offset 0x1827178d0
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
		File Offset 0x027168D0
		Ram Offset 0x182717ad0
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
		File Offset 0x02716620
		Ram Offset 0x182717820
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
		File Offset 0x027167C0
		Ram Offset 0x1827179c0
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
		File Offset 0x027162D0
		Ram Offset 0x1827174d0
		Virtual Method Slot: 65535

	Method: write_video_frame:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x02716A20
		Ram Offset 0x182717c20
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
		File Offset 0x027169A0
		Ram Offset 0x182717ba0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: aud_samples
			Type: System.IntPtr
			Default Value: 
	Method: finish_video_and_audio_encoding:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x027163B0
		Ram Offset 0x1827175b0
		Virtual Method Slot: 65535

	Method: finish_video_encoding:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x02716420
		Ram Offset 0x182717620
		Virtual Method Slot: 65535

	Method: finish_audio_encoding:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x02716340
		Ram Offset 0x182717540
		Virtual Method Slot: 65535

	Method: cleanup:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02716260
		Ram Offset 0x182717460
		Virtual Method Slot: 65535

	Method: get__FrameTime:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x027165B0
		Ram Offset 0x1827177b0
		Virtual Method Slot: 65535

	Method: get_IsRecording:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02716550
		Ram Offset 0x182717750
		Virtual Method Slot: 65535

	Method: get_EncodeVideoNext:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x027164F0
		Ram Offset 0x1827176f0
		Virtual Method Slot: 65535

	Method: get_AudioBufferSize:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x02716490
		Ram Offset 0x182717690
		Virtual Method Slot: 65535

	Method: InitializeEncoding:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02714A30
		Ram Offset 0x182715c30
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
		File Offset 0x02713AE0
		Ram Offset 0x182714ce0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: encodingSettings
			Type: ProjectM.VideoRecordingUtility/EncodingSettings
			Default Value: 
	Method: InitializeAudioVideoEncoding:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02713EB0
		Ram Offset 0x1827150b0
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
		File Offset 0x02714C50
		Ram Offset 0x182715e50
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
		File Offset 0x02712D70
		Ram Offset 0x182713f70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tex
			Type: UnityEngine.Texture2D
			Default Value: 
	Method: EncodeAudio:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02712780
		Ram Offset 0x182713980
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
		File Offset 0x027153B0
		Ram Offset 0x1827165b0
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
		File Offset 0x02715490
		Ram Offset 0x182716690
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
		File Offset 0x02713180
		Ram Offset 0x182714380
		Virtual Method Slot: 65535

	Method: WriteAudioVideoToEncoder:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02715830
		Ram Offset 0x182716a30
		Virtual Method Slot: 65535

	Method: EnhcodeNonPlanarAudio:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x027132A0
		Ram Offset 0x1827144a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: audioData
			Type: ProjectM.VideoRecordingUtility/AudioData
			Default Value: 
	Method: EnhcodeNonPlanarAudio:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x02713420
		Ram Offset 0x182714620
		Virtual Method Slot: 65535

		Parameter 0:
			Name: audioData
			Type: System.Single[]
			Default Value: 
	Method: EnhcodePlanarAudio:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x00C796F0
		Ram Offset 0x180c7a8f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: audioData
			Type: ProjectM.VideoRecordingUtility/AudioData
			Default Value: 
	Method: WriteVideoToEncoder:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02715E20
		Ram Offset 0x182717020
		Virtual Method Slot: 65535

	Method: TheadSafeEncodingStop:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027157D0
		Ram Offset 0x1827169d0
		Virtual Method Slot: 65535

	Method: FinishEncoding:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x027137D0
		Ram Offset 0x1827149d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: onProgress
			Type: System.Action`1<System.Single>
			Default Value: 
	Method: FinishVideoEncoding:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02713880
		Ram Offset 0x182714a80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: onProgress
			Type: System.Action`1<System.Single>
			Default Value: 
	Method: FinishAudioVideoEncoding:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02713540
		Ram Offset 0x182714740
		Virtual Method Slot: 65535

		Parameter 0:
			Name: onProgress
			Type: System.Action`1<System.Single>
			Default Value: 
	Method: Cleanup:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027126E0
		Ram Offset 0x1827138e0
		Virtual Method Slot: 65535

	Method: HandleError:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02713B40
		Ram Offset 0x182714d40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: code
			Type: System.Int32
			Default Value: 
	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02716090
		Ram Offset 0x182717290
		Virtual Method Slot: 65535
