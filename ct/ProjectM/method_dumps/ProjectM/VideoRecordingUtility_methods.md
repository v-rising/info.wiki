Type: VideoRecordingUtility


	Generated Pseudocode:

	Declaring Type: ProjectM.VideoRecordingUtility
	static System.Int32 initialize_audio_video_encoding(System.Int32 width, System.Int32 height, System.Int32 frame_rate, System.Int32 video_bitrate, System.Int32 sample_rate, System.Int32 per_frame_audio_samples, System.Int32 audio_bitrate, System.Boolean uncompressed, System.Boolean fast_compression, System.IntPtr filename)
		. = 12
		. = 31
		return constant4



	Generated Pseudocode:

	Declaring Type: ProjectM.VideoRecordingUtility
	static System.Int32 initialize_video_only_encoding(System.Int32 width, System.Int32 height, System.Int32 frame_rate, System.Int32 video_bitrate, System.Boolean uncompressed, System.Boolean fast_compression, System.IntPtr filename)
		. = 12
		. = 30
		return constant4



	Generated Pseudocode:

	Declaring Type: ProjectM.VideoRecordingUtility
	static System.Int32 initialize_audio_only_encoding(System.Int32 sample_rate, System.Int32 per_frame_audio_samples, System.Int32 audio_bitrate, System.Boolean uncompressed, System.IntPtr filename)
		. = 12
		. = 30
		return constant4



	Generated Pseudocode:

	Declaring Type: ProjectM.VideoRecordingUtility
	static System.Int32 initialize_audio_video_encoding_pre_post_media(System.Int32 width, System.Int32 height, System.Int32 frame_rate, System.Int32 video_bitrate, System.Int32 sample_rate, System.Int32 per_frame_audio_samples, System.Int32 audio_bitrate, System.Boolean uncompressed, System.Boolean fast_compression, System.IntPtr filename, System.IntPtr post_media_filename, System.IntPtr pre_media_filename)
		. = 12
		. = 46
		. = 1
		. = 2
		. = 60
		return constant12



	Generated Pseudocode:

	Declaring Type: ProjectM.VideoRecordingUtility
	static System.Boolean expecting_video_next()
		System.Boolean local7 = constant5 != 0
		return local7



	Generated Pseudocode:

	Declaring Type: ProjectM.VideoRecordingUtility
	static System.Int32 write_video_frame(System.IntPtr rgb24Data, System.Int32 skipped_frames)
		return constant5



	Generated Pseudocode:

	Declaring Type: ProjectM.VideoRecordingUtility
	static System.Int32 write_audio_frame(System.IntPtr aud_samples)
		return constant5



	Generated Pseudocode:

	Declaring Type: ProjectM.VideoRecordingUtility
	static System.Int32 finish_video_and_audio_encoding()
		return constant5



	Generated Pseudocode:

	Declaring Type: ProjectM.VideoRecordingUtility
	static System.Int32 finish_video_encoding()
		return constant5



	Generated Pseudocode:

	Declaring Type: ProjectM.VideoRecordingUtility
	static System.Int32 finish_audio_encoding()
		return constant5



	Generated Pseudocode:

	Declaring Type: ProjectM.VideoRecordingUtility
	static System.Void cleanup()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.VideoRecordingUtility
	static System.Single get__FrameTime()
		return constant11



	Generated Pseudocode:

	Declaring Type: ProjectM.VideoRecordingUtility
	static System.Boolean get_IsRecording()
		System.Boolean _Recording = ProjectM.VideoRecordingUtility._Recording
		return _Recording



	Generated Pseudocode:

	Declaring Type: ProjectM.VideoRecordingUtility
	static System.Boolean get_EncodeVideoNext()
		System.Boolean _EncodeVideoNext = ProjectM.VideoRecordingUtility._EncodeVideoNext
		return _EncodeVideoNext



	Generated Pseudocode:

	Declaring Type: ProjectM.VideoRecordingUtility
	static System.UInt32 get_AudioBufferSize()
		System.UInt32 _AudioBufferSize = ProjectM.VideoRecordingUtility._AudioBufferSize
		return _AudioBufferSize



	Generated Pseudocode:

	Declaring Type: ProjectM.VideoRecordingUtility
	static System.Boolean InitializeEncoding(ProjectM.VideoRecordingUtility/EncodingSettings settings, ProjectM.VideoRecordingUtility/AudioSetup audioSetup)

		if (VideoRecordingUtility == 0)
		    System.UInt32 local5 = audioSetup.Channels

		    System.Boolean boolean = ProjectM.VideoRecordingUtility.InitializeVideoOnlyEncoding()
		else
		    System.UInt32 sampleBufferSize = audioSetup.SampleBufferSize

		    System.Boolean boolean2 = ProjectM.VideoRecordingUtility.InitializeAudioVideoEncoding()
		endif
        
		return boolean2



	Generated Pseudocode:

	Declaring Type: ProjectM.VideoRecordingUtility
	static System.String GetExtension(ProjectM.VideoRecordingUtility/EncodingSettings encodingSettings)
		string local1 =  == 0 ? ".webm" : ".avi"
		return local1



	Generated Pseudocode:

	Declaring Type: ProjectM.VideoRecordingUtility
	static System.Boolean InitializeAudioVideoEncoding(System.Int32 width, System.Int32 height, System.Int32 frameRate, System.Int32 videoBitrate, System.Int32 audioBitrate, System.String filename, System.Boolean uncompressed, System.Boolean fast_compression, System.UInt32 channels, System.Int32 sampleRate, System.UInt32 sampleBufferSize, System.String preMediaFilname, System.String postMediaFilename)

		[instruction error - managed method being called is null]

		if (constant30 == 0)
		    System.Int64 local14 = 6
		    System.String[] local15 = new System.String[6]

		    if ("Frame Buffer width: " != 0)

		        if ("Frame Buffer width: " == 0)
                    goto INSN_182715B5B
                endif
		    endif
            
		    local15[0] = "Frame Buffer width: "

		    System.String string = .ToString()

		    if (string == 0)
                goto INSN_1827152BA
            endif

		    if (string == 0)
                goto INSN_182715B7B
            endif

		    INSN_1827152BA:
		    local15[1] = string

		    if ("height: " == 0)
                goto INSN_1827152FE
            endif

		    if ("height: " == 0)
                goto INSN_182715B9B
            endif

		    INSN_1827152FE:
		    local15[2] = "height: "

		    System.String string2 = .ToString()

		    if (string2 == 0)
                goto INSN_182715342
            endif

		    if (string2 == 0)
                goto INSN_182715BBB
            endif

		    INSN_182715342:
		    local15[3] = string2

		    if (", frameRate: " == 0)
                goto INSN_182715386
            endif

		    if (", frameRate: " == 0)
                goto INSN_182715BDB
            endif

		    INSN_182715386:
		    local15[4] = ", frameRate: "

		    System.String string3 = .ToString()

		    if (string3 == 0)
                goto INSN_1827153CA
            endif

		    if (string3 == 0)
                goto INSN_182715BFB
            endif

		    INSN_1827153CA:
		    local15[5] = string3

		    System.String string4 = System.String.Concat(local15) //(String[] values)

		    UnityEngine.Debug.Log(string4) //(Object message)
		    ProjectM.VideoRecordingUtility._AudioBufferSize = string4
		    ProjectM.VideoRecordingUtility._AudioSamplesRate = VideoRecordingUtility
		     += 20

		    System.String string5 = .ToString()
		     += 24

		    System.String string6 = .ToString()
		    ulong local29 = 0

		    System.String string7 = System.String.Concat("Audio buffer size: ", string5, ", audio samples rate: ", string6) //(String str0, String str1, String str2, String str3)

		    UnityEngine.Debug.Log(string7) //(Object message)
		    ProjectM.VideoRecordingUtility._AudioChannels = VideoRecordingUtility
		     += 16

		    System.String string8 = .ToString()

		    System.String string9 = System.String.Concat(string8, " channels, only stereo i supported at the moment") //(String str0, String str1)

		    UnityEngine.Debug.LogError(string9) //(Object message)

		    UnityEngine.Debug.Log("AudioSpeakerMode.Mono, will be dublicated to stereo") //(Object message)

		    System.IntPtr intPtr = System.Runtime.InteropServices.Marshal.StringToHGlobalAnsi()

		    if (string3 != 0)
                goto INSN_18271570F
            endif

		    if (string9 != 0)
                goto INSN_18271570F
            endif
		    System.Int32 _AudioSamplesRate = ProjectM.VideoRecordingUtility._AudioSamplesRate
		    System.UInt32 _AudioBufferSize = ProjectM.VideoRecordingUtility._AudioBufferSize

		    INSN_18271570F:

		    if (_AudioBufferSize == 0)
                goto INSN_182715741
            endif

		    System.IntPtr intPtr2 = System.Runtime.InteropServices.Marshal.StringToHGlobalAnsi()

		    INSN_182715741:

		    System.IntPtr intPtr3 = System.Runtime.InteropServices.Marshal.StringToHGlobalAnsi()
		    System.Int32 _AudioSamplesRate2 = ProjectM.VideoRecordingUtility._AudioSamplesRate
		    System.UInt32 _AudioBufferSize2 = ProjectM.VideoRecordingUtility._AudioBufferSize

		    System.Runtime.InteropServices.Marshal.FreeHGlobal(intPtr2) //(IntPtr hglobal)
		    intPtr2 = intPtr3

		    System.Runtime.InteropServices.Marshal.FreeHGlobal(intPtr2) //(IntPtr hglobal)
		    ulong local50 = 0

		    System.Runtime.InteropServices.Marshal.FreeHGlobal(intPtr) //(IntPtr hglobal)
		    ulong local51 = 0

		    System.Boolean boolean = ProjectM.VideoRecordingUtility.expecting_video_next()
		    ProjectM.VideoRecordingUtility._EncodeVideoNext = boolean

		    System.String string10 = System.String.Concat("Initialized video recording succesfully, writing to file ", local50) //(String str0, String str1)

		    UnityEngine.Debug.Log(string10) //(Object message)
		    . = 0
		    . = 0
		    ProjectM.VideoRecordingUtility._Framerate = VideoRecordingUtility
		    ulong local56 = 0

		    System.Single time = UnityEngine.Time.time
		    ulong local58 = 0

		    System.Single _FrameTime = ProjectM.VideoRecordingUtility._FrameTime
		    ProjectM.VideoRecordingUtility._NextEncodeTime = _FrameTime
		    . = 0
		    System.Threading.ThreadStart threadStart = new System.Threading.ThreadStart()
		    ulong local62 = 0

		    threadStart..ctor(local62, {'EncodeWorker' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		    System.Threading.Thread thread = new System.Threading.Thread()

		    thread..ctor(threadStart) //(ThreadStart start)
		     += 32
		    ProjectM.VideoRecordingUtility._Recording = thread
		    System.Threading.Thread _Thread = ProjectM.VideoRecordingUtility._Thread
		    System.Int64 local67 = 1

		    _Thread.IsBackground = local67
		    System.Threading.Thread _Thread2 = ProjectM.VideoRecordingUtility._Thread

		    _Thread2.Name = "Encoding Thread"
		    System.Threading.Thread _Thread3 = ProjectM.VideoRecordingUtility._Thread

		    _Thread3.Start()
		    System.Int64 local72 = 1
		    return local72

		    if ( == 4)
                goto INSN_182715AE0
            endif

		    if ( != 0)
                goto INSN_182715AE0
            endif

		    INSN_182715AE0:

		    ProjectM.VideoRecordingUtility.HandleError()
		endif
        

		UnityEngine.Debug.LogWarning("Give your video a name first!") //(Object message)
		ulong local76 = 0
		return local76

		UnityEngine.Debug.LogWarning("Calling InitializeEncodingDef() when already in recording mode") //(Object message)
		ulong local78 = 0
		return local78

		INSN_182715B5B:

		INSN_182715B7B:

		INSN_182715B9B:

		INSN_182715BBB:

		INSN_182715BDB:

		INSN_182715BFB:



	Generated Pseudocode:

	Declaring Type: ProjectM.VideoRecordingUtility
	static System.Boolean InitializeVideoOnlyEncoding(System.Int32 width, System.Int32 height, System.Int32 frameRate, System.Int32 videoBitrate, System.String filename, System.Boolean uncompressed, System.Boolean fast_compression)
		System.Int64 local7 = 6
		System.String[] local8 = new System.String[6]

		if ("Frame Buffer width: " != 0)

		    if ("Frame Buffer width: " == 0)
                goto INSN_1827164DD
            endif
		endif
        
		local8[0] = "Frame Buffer width: "

		System.String string = .ToString()

		if (string == 0)
            goto INSN_182715FF1
        endif

		if (string == 0)
            goto INSN_1827164FD
        endif

		INSN_182715FF1:
		local8[1] = string

		if ("height: " == 0)
            goto INSN_182716035
        endif

		if ("height: " == 0)
            goto INSN_18271651D
        endif

		INSN_182716035:
		local8[2] = "height: "

		System.String string2 = .ToString()

		if (string2 == 0)
            goto INSN_18271607D
        endif

		if (string2 == 0)
            goto INSN_18271653D
        endif

		INSN_18271607D:
		local8[3] = string2

		if (", frameRate: " == 0)
            goto INSN_1827160C1
        endif

		if (", frameRate: " == 0)
            goto INSN_18271655D
        endif

		INSN_1827160C1:
		local8[4] = ", frameRate: "

		System.String string3 = .ToString()

		if (string3 == 0)
            goto INSN_182716109
        endif

		if (string3 == 0)
            goto INSN_18271657D
        endif

		INSN_182716109:
		local8[5] = string3

		System.String string4 = System.String.Concat(local8) //(String[] values)

		UnityEngine.Debug.Log(string4) //(Object message)

		System.IntPtr intPtr = System.Runtime.InteropServices.Marshal.StringToHGlobalAnsi()

		System.Runtime.InteropServices.Marshal.FreeHGlobal(intPtr) //(IntPtr hglobal)
		ulong local31 = 0

		System.Boolean boolean = ProjectM.VideoRecordingUtility.expecting_video_next()
		ProjectM.VideoRecordingUtility._EncodeVideoNext = boolean

		System.String string5 = System.String.Concat()

		UnityEngine.Debug.Log(string5) //(Object message)
		. = 0
		. = 1
		ProjectM.VideoRecordingUtility._Framerate = constant116
		ulong local36 = 0

		System.Single time = UnityEngine.Time.time
		ulong local38 = 0

		System.Single _FrameTime = ProjectM.VideoRecordingUtility._FrameTime
		ProjectM.VideoRecordingUtility._NextEncodeTime = _FrameTime
		. = 0
		System.Threading.ThreadStart threadStart = new System.Threading.ThreadStart()
		ulong local42 = 0

		threadStart..ctor(local42, {'EncodeWorker' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Threading.Thread thread = new System.Threading.Thread()

		thread..ctor(threadStart) //(ThreadStart start)
		 += 32
		ProjectM.VideoRecordingUtility._Recording = thread
		System.Threading.Thread _Thread = ProjectM.VideoRecordingUtility._Thread
		System.Int64 local47 = 1

		_Thread.IsBackground = local47
		System.Threading.Thread _Thread2 = ProjectM.VideoRecordingUtility._Thread

		_Thread2.Name = "Encoding Thread"
		System.Threading.Thread _Thread3 = ProjectM.VideoRecordingUtility._Thread

		_Thread3.Start()
		System.Int64 local52 = 1
		return local52

		if ( == 4)
            goto INSN_182716498
        endif

		if ( != 0)
            goto INSN_182716498
        endif

		INSN_182716498:

		ProjectM.VideoRecordingUtility.HandleError()

		UnityEngine.Debug.LogWarning("Calling InitializeVideoOnlyEncoding() when already in recording mode") //(Object message)
		ulong local56 = 0
		return local56

		INSN_1827164DD:

		INSN_1827164FD:

		INSN_18271651D:

		INSN_18271653D:

		INSN_18271655D:

		INSN_18271657D:



	Generated Pseudocode:

	Declaring Type: ProjectM.VideoRecordingUtility
	static System.Boolean EncodeTexture(UnityEngine.Texture2D tex)
		ulong local1 = 0

		System.Byte[] rawTextureData = tex.GetRawTextureData()
		ulong local4 = 0
		ulong local5 = 0

		System.Int32 captureFramerate = UnityEngine.Time.captureFramerate

		if (captureFramerate == 0)
		    ulong local7 = 0

		    System.Single time = UnityEngine.Time.time
		    ulong local9 = 0
		    System.Single _NextEncodeTime = ProjectM.VideoRecordingUtility._NextEncodeTime

		    System.Single _FrameTime = ProjectM.VideoRecordingUtility._FrameTime

		    if (time > _FrameTime)
		        ulong local12 = 0
		        System.Single _NextEncodeTime2 = ProjectM.VideoRecordingUtility._NextEncodeTime

		        System.Single _FrameTime2 = ProjectM.VideoRecordingUtility._FrameTime
		        local5 += 1
		        ProjectM.VideoRecordingUtility._NextEncodeTime = _FrameTime2
		    endif
            
		endif
        
		System.Collections.Concurrent.BlockingCollection`1<ProjectM.VideoRecordingUtility/FrameData> _FrameBuffer = ProjectM.VideoRecordingUtility._FrameBuffer

		_FrameBuffer.Add(local5) //(T item)
		System.Single _NextEncodeTime3 = ProjectM.VideoRecordingUtility._NextEncodeTime
		ulong local18 = 0

		System.Single _FrameTime3 = ProjectM.VideoRecordingUtility._FrameTime
		ProjectM.VideoRecordingUtility._NextEncodeTime = _FrameTime3
		. = 1
		System.Threading.AutoResetEvent _VideoSyncHandle = ProjectM.VideoRecordingUtility._VideoSyncHandle

		System.Boolean boolean = _VideoSyncHandle.WaitOne(0x2710) //(Int32 millisecondsTimeout)
		. = 0

		if (boolean != False)
            goto INSN_1827142EF
        endif

		UnityEngine.Debug.LogError("EncodeTexture, Encoder stalled, BAD!") //(Object message)
		ulong local23 = 0
		return local23

		INSN_1827142EF:
		return True

		UnityEngine.Debug.LogError("The encoder failed and the thread stopped") //(Object message)
		ulong local25 = 0
		return local25

		UnityEngine.Debug.LogWarning("Trying to encode texture before setting it up with InitializeEncodingDef()") //(Object message)
		ulong local27 = 0
		return local27
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VideoRecordingUtility
	static System.Boolean EncodeAudio(System.Single[] audioData, System.Int32 channels)
		System.Int32 length = audioData.Length
		System.UInt32 _AudioChannels = ProjectM.VideoRecordingUtility._AudioChannels

		if (_AudioChannels == constant54)
		    System.UInt32 _AudioBufferSize = ProjectM.VideoRecordingUtility._AudioBufferSize

		    if (_AudioBufferSize == length)

		        if (constant61 != 1)

		            ProjectM.VideoRecordingUtility.QueNonPlanarAudio()
		            System.Int64 local6 = 1
		            return local6
		        endif
                
		        System.Int32 length2 = audioData.Length
		        length2 += length2
		        System.Single[] local8 = new System.Single[length2]
		        ulong local9 = 0
		        System.Int32 length3 = local8.Length

		        if (local9 >= length3)
                    goto INSN_182713C48
                endif
		        local9 -= length2
		        System.Single single = audioData[local9]
		        local8[0] = single
		        System.Int32 1 = 1
		        System.Single single2 = audioData[local9]
		        local9 += 2
		        local8[0] = single2

		        INSN_182713C48:

		        ProjectM.VideoRecordingUtility.QueNonPlanarAudio()
		        System.Int64 local14 = 1
		        return local14

		        UnityEngine.Debug.LogError("No channels in audio data, da fuck?") //(Object message)
		        ulong local16 = 0
		        return local16
		    endif
            

		    UnityEngine.Debug.LogError("Buffer size not the same?") //(Object message)
		    ulong local18 = 0
		    return local18
		endif
        
		System.Int64 local19 = 5
		System.String[] local20 = new System.String[5]
		local20[0] = "Switching channel count from "
		 += 16

		System.String string = .ToString()
		local20[1] = string
		local20[2] = " to "

		System.String string2 = .ToString()
		local20[3] = string2
		local20[4] = " during encoding which is not allowed. If you are in the editor you might have started the game with audio muted, this does not work for some reason. Try starting the game unmuted (muting after game has started is fine)"

		System.String string3 = System.String.Concat(local20) //(String[] values)

		UnityEngine.Debug.LogError(string3) //(Object message)
		ulong local28 = 0
		return local28

		UnityEngine.Debug.LogError("The encoder failed and the thread stopped") //(Object message)
		ulong local30 = 0
		return local30

		UnityEngine.Debug.LogWarning("Trying to encode audio data before setting it up with InitializeEncodingDef()") //(Object message)
		ulong local32 = 0
		return local32
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VideoRecordingUtility
	static System.Void QueNonPlanarAudio(System.Single[] audioData, System.Int32 channels)
		ulong local2 = 0
		System.Collections.Concurrent.BlockingCollection`1<ProjectM.VideoRecordingUtility/AudioData> _AudioBuffer = ProjectM.VideoRecordingUtility._AudioBuffer

		_AudioBuffer.Add()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VideoRecordingUtility
	static System.Void QuePlanarAudio(System.Single[] audioData, System.Int32 channels)
		ulong local2 = 0
		System.Int32 length = audioData.Length
		length -= channels
		channels = length
		System.Single[] local4 = new System.Single[channels]
		channels = length
		System.Single[] local5 = new System.Single[channels]
		ulong local6 = 0

		if (length > 0)
		    ulong local7 = 0
		    System.Single single = audioData[local7]
		    local7 += 1
		    local4[0] = single
		    System.Single single2 = audioData[local7]
		    local6 += 1
		    local7 += 2
		    local5[0] = single2
		endwhile
        
		goto INSN_182716979
        
		  = new [0]
		System.Single[] local10 = new System.Single[single2]
		ulong local11 = 0

		if (single2 <= 0)
            goto INSN_18271688D
        endif
		ulong local12 = 0
		System.Single single3 = audioData[local12]
		local12 += 1
		single2. = single3
		System.Single single4 = audioData[local12]
		local11 += 1
		local12 += 2
		local10[0] = single4
		endwhile
    
		goto INSN_1827169B9
    
		System.Int32 length2 = audioData.Length
		  = new [0]
		System.Int32 length3 = audioData.Length
		single2 = single4
		System.Single[] local17 = new System.Single[length3]
		System.Int32 length4 = audioData.Length

		System.Array.Copy()
		System.Int32 length5 = audioData.Length
		ulong local23 = 0
		ulong local25 = 0

		System.Array.Copy(audioData, local25, local17, local23, length5) //(Array sourceArray, Int32 sourceIndex, Array destinationArray, Int32 destinationIndex, Int32 length)
		endif

		System.Collections.Concurrent.BlockingCollection`1<ProjectM.VideoRecordingUtility/AudioData> _AudioBuffer = ProjectM.VideoRecordingUtility._AudioBuffer

		_AudioBuffer.Add()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VideoRecordingUtility
	static System.Void EncodeWorker()
		ulong local0 = 0

		System.Boolean boolean = ProjectM.VideoRecordingUtility.WriteAudioVideoToEncoder()

		if ( != 4)

		    if ( == 0)
		    endif
            
		    ulong local2 = 0

		    System.Boolean boolean2 = ProjectM.VideoRecordingUtility.WriteVideoToEncoder()

		    if (boolean2 == False)
                goto INSN_182714466
            endif
		    ulong local5 = 0

		    System.Threading.Thread.Sleep(local5) //(Int32 millisecondsTimeout)

		    INSN_182714466:

		    if ( == 4)
                goto INSN_182714484
            endif

		    if ( != 0)
                goto INSN_182714484
            endif

		    INSN_182714484:
		    . = 1
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.VideoRecordingUtility
	static System.Boolean WriteAudioVideoToEncoder()
		ulong local0 = 0
		System.Collections.Concurrent.BlockingCollection`1<ProjectM.VideoRecordingUtility/AudioData> _AudioBuffer = ProjectM.VideoRecordingUtility._AudioBuffer

		System.Boolean boolean = _AudioBuffer.TryTake(local0) //(T& item)

		if (boolean == False)
		    System.Action updateSound = ProjectM.VideoRecordingUtility.UpdateSound
		    ulong local5 = 0

		    updateSound.Invoke()
		    return True

		    if (local5 != 0)
		    endif
            

		    System.Int32 int32 = ProjectM.VideoRecordingUtility.EnhcodeNonPlanarAudio(local0) //(AudioData audioData)
		    ulong local8 = 0

		    System.Boolean boolean2 = ProjectM.VideoRecordingUtility.expecting_video_next()
		    ProjectM.VideoRecordingUtility._EncodeVideoNext = boolean2
		    System.Collections.Concurrent.BlockingCollection`1<ProjectM.VideoRecordingUtility/FrameData> _FrameBuffer = ProjectM.VideoRecordingUtility._FrameBuffer

		    System.Int32 count = _FrameBuffer.Count
		    System.Collections.Concurrent.BlockingCollection`1<ProjectM.VideoRecordingUtility/AudioData> _AudioBuffer2 = ProjectM.VideoRecordingUtility._AudioBuffer

		    System.Int32 count2 = _AudioBuffer2.Count

		    if (count2 <= 0)
                goto INSN_182716D35
            endif

		    INSN_182716D35:
		    System.Threading.AutoResetEvent _AudioSyncHandle = ProjectM.VideoRecordingUtility._AudioSyncHandle

		    if ( == 4)
                goto INSN_182716DB0
            endif

		    if ( != 0)
                goto INSN_182716DB0
            endif

		    INSN_182716DB0:
		    System.Collections.Concurrent.BlockingCollection`1<ProjectM.VideoRecordingUtility/FrameData> _FrameBuffer2 = ProjectM.VideoRecordingUtility._FrameBuffer

		    System.Boolean boolean3 = _FrameBuffer2.TryTake(local0) //(T& item)

		    if (boolean3 != False)
		        System.Int32 3 = 3

		        System.Runtime.InteropServices.GCHandle gCHandle = System.Runtime.InteropServices.GCHandle.Alloc(local0, 3) //(Object value, GCHandleType type)

		        System.IntPtr intPtr = System.Runtime.InteropServices.Marshal.UnsafeAddrOfPinnedArrayElement<System.Byte>()

		        System.Int32 int322 = ProjectM.VideoRecordingUtility.write_video_frame(intPtr, local0) //(IntPtr rgb24Data, Int32 skipped_frames)

		        .Free()
		        ulong local24 = 0

		        System.Boolean boolean4 = ProjectM.VideoRecordingUtility.expecting_video_next()
		        ProjectM.VideoRecordingUtility._EncodeVideoNext = boolean4
		        System.Collections.Concurrent.BlockingCollection`1<ProjectM.VideoRecordingUtility/FrameData> _FrameBuffer3 = ProjectM.VideoRecordingUtility._FrameBuffer

		        System.Int32 count3 = _FrameBuffer3.Count
		        System.Collections.Concurrent.BlockingCollection`1<ProjectM.VideoRecordingUtility/AudioData> _AudioBuffer3 = ProjectM.VideoRecordingUtility._AudioBuffer

		        System.Int32 count4 = _AudioBuffer3.Count

		        if (count4 <= 0)
                    goto INSN_182716F7D
                endif

		        INSN_182716F7D:
		        System.Threading.AutoResetEvent _VideoSyncHandle = ProjectM.VideoRecordingUtility._VideoSyncHandle

		        System.Boolean boolean5 = _VideoSyncHandle.Set()

		        if (1 == 0)

		            ProjectM.VideoRecordingUtility.HandleError(int322) //(Int32 code)
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VideoRecordingUtility
	static System.Int32 EnhcodeNonPlanarAudio(ProjectM.VideoRecordingUtility/AudioData audioData)
		System.Int32 3 = 3

		System.Runtime.InteropServices.GCHandle gCHandle = System.Runtime.InteropServices.GCHandle.Alloc()

		System.IntPtr intPtr = System.Runtime.InteropServices.Marshal.UnsafeAddrOfPinnedArrayElement<System.Single>()

		.Free()
		return constant31



	Generated Pseudocode:

	Declaring Type: ProjectM.VideoRecordingUtility
	static System.Int32 EnhcodeNonPlanarAudio(System.Single[] audioData)
		System.Int32 3 = 3

		System.Runtime.InteropServices.GCHandle gCHandle = System.Runtime.InteropServices.GCHandle.Alloc(audioData, 3) //(Object value, GCHandleType type)

		System.IntPtr intPtr = System.Runtime.InteropServices.Marshal.UnsafeAddrOfPinnedArrayElement<System.Single>()

		.Free()
		return constant22



	Generated Pseudocode:

	Declaring Type: ProjectM.VideoRecordingUtility
	static System.Int32 EnhcodePlanarAudio(ProjectM.VideoRecordingUtility/AudioData audioData)
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: ProjectM.VideoRecordingUtility
	static System.Boolean WriteVideoToEncoder()
		ulong local0 = 0
		System.Int32 True = 1
		System.Collections.Concurrent.BlockingCollection`1<ProjectM.VideoRecordingUtility/FrameData> _FrameBuffer = ProjectM.VideoRecordingUtility._FrameBuffer

		System.Boolean boolean = _FrameBuffer.TryTake(local0) //(T& item)

		if (boolean != False)
		    System.Int32 3 = 3

		    System.Runtime.InteropServices.GCHandle gCHandle = System.Runtime.InteropServices.GCHandle.Alloc(local0, 3) //(Object value, GCHandleType type)

		    System.IntPtr intPtr = System.Runtime.InteropServices.Marshal.UnsafeAddrOfPinnedArrayElement<System.Byte>()

		    System.Int32 int32 = ProjectM.VideoRecordingUtility.write_video_frame(intPtr, local0) //(IntPtr rgb24Data, Int32 skipped_frames)

		    .Free()
		    System.Collections.Concurrent.BlockingCollection`1<ProjectM.VideoRecordingUtility/FrameData> _FrameBuffer2 = ProjectM.VideoRecordingUtility._FrameBuffer

		    System.Int32 count = _FrameBuffer2.Count
		    System.Threading.AutoResetEvent _VideoSyncHandle = ProjectM.VideoRecordingUtility._VideoSyncHandle

		    System.Boolean boolean2 = _VideoSyncHandle.Set()

		    if (True == 0)
		    endif
            
		    return True

		    ProjectM.VideoRecordingUtility.HandleError()
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VideoRecordingUtility
	static System.Void TheadSafeEncodingStop()
		. = 1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.VideoRecordingUtility
	static System.Boolean FinishEncoding(System.Action`1<System.Single> onProgress)

		System.Boolean boolean = ProjectM.VideoRecordingUtility.FinishAudioVideoEncoding(onProgress) //(Action`1 onProgress)
		return boolean

		if ( != 4)

		    if ( == 0)
		    endif
            

		    System.Boolean boolean2 = ProjectM.VideoRecordingUtility.FinishVideoEncoding(onProgress) //(Action`1 onProgress)
		    return boolean2



	Generated Pseudocode:

	Declaring Type: ProjectM.VideoRecordingUtility
	static System.Boolean FinishVideoEncoding(System.Action`1<System.Single> onProgress)
		System.Threading.Thread _Thread = ProjectM.VideoRecordingUtility._Thread
		ulong local2 = 0

		_Thread.Join()

		if (onProgress != 0)

		    onProgress.Invoke(local2) //(T obj)
		endif
        
		System.Threading.AutoResetEvent _VideoSyncHandle = ProjectM.VideoRecordingUtility._VideoSyncHandle

		System.Boolean boolean = _VideoSyncHandle.Set()
		ulong local13 = 0

		UnityEngine.Debug.Log("Finished video succesfully") //(Object message)

		if (onProgress == 0)
            goto INSN_182714C64
        endif

		onProgress.Invoke(local13) //(T obj)

		INSN_182714C64:
		return True

		ProjectM.VideoRecordingUtility.HandleError()
		ulong local15 = 0
		return local15

		UnityEngine.Debug.LogWarning("Trying to finish video encoding before setting it up with InitializeEncodingDef()") //(Object message)
		ulong local17 = 0
		return local17
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VideoRecordingUtility
	static System.Boolean FinishAudioVideoEncoding(System.Action`1<System.Single> onProgress)
		System.Threading.Thread _Thread = ProjectM.VideoRecordingUtility._Thread
		ulong local2 = 0

		_Thread.Join()

		if (onProgress != 0)

		    onProgress.Invoke(local2) //(T obj)
		endif
        
		System.Threading.AutoResetEvent _VideoSyncHandle = ProjectM.VideoRecordingUtility._VideoSyncHandle

		System.Boolean boolean = _VideoSyncHandle.Set()
		System.Threading.AutoResetEvent _AudioSyncHandle = ProjectM.VideoRecordingUtility._AudioSyncHandle

		System.Boolean boolean2 = _AudioSyncHandle.Set()
		ulong local16 = 0

		UnityEngine.Debug.Log("Finished video & audio succesfully") //(Object message)

		if (onProgress == 0)
            goto INSN_182714946
        endif

		onProgress.Invoke(local16) //(T obj)

		INSN_182714946:
		return True

		ProjectM.VideoRecordingUtility.HandleError()
		ulong local18 = 0
		return local18

		UnityEngine.Debug.LogWarning("Trying to finish audio & video encoding before setting it up with InitializeEncodingDef()") //(Object message)
		ulong local20 = 0
		return local20
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VideoRecordingUtility
	static System.Void Cleanup()
		ulong local0 = 0

		ProjectM.VideoRecordingUtility.cleanup()

		UnityEngine.Debug.Log("Video recording cleanup done") //(Object message)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.VideoRecordingUtility
	static System.Void HandleError(System.Int32 code)
		ulong local2 = 0
		ulong local3 = 0

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'ErrorCodes' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Array values = System.Enum.GetValues(typeFromHandle) //(Type enumType)

		System.Collections.IEnumerator enumerator = values.GetEnumerator()

		if (enumerator == 0)
            goto INSN_182714FAE
        endif
		endwhile
    
		goto INSN_18271509C
    
		local12 = enumerator

		[instruction error - managed method being called is null]
		local13 = local12

		System.String string = System.String.Concat()

		UnityEngine.Debug.LogError(string) //(Object message)

		INSN_182714FAE:

		if (local2 == 0)
        goto INSN_182714FF3
    endif

		INSN_182714FF3:

		if (local17 != 0)
        goto INSN_1827150A2
    endif

		if (local11 != 0)
        goto INSN_18271504A
    endif

		System.String string2 = .ToString()

		System.String string3 = System.String.Concat("Unknown Error in video encoding: ", string2) //(String str0, String str1)

		UnityEngine.Debug.LogError(string3) //(Object message)

		INSN_18271504A:
		ulong local24 = 0

		ProjectM.VideoRecordingUtility.cleanup()
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_18271509C:
		throw new System.NullReferenceException()

		INSN_1827150A2:



	Generated Pseudocode:

	Declaring Type: ProjectM.VideoRecordingUtility
	static System.Void .cctor()
		System.Threading.AutoResetEvent autoResetEvent = new System.Threading.AutoResetEvent()
		ulong local2 = 0

		autoResetEvent..ctor(local2) //(Boolean initialState)
		 += 48
		ProjectM.VideoRecordingUtility._Recording = autoResetEvent
		System.Threading.AutoResetEvent autoResetEvent2 = new System.Threading.AutoResetEvent()
		ulong local5 = 0

		autoResetEvent2..ctor(local5) //(Boolean initialState)
		 += 56
		ProjectM.VideoRecordingUtility._Recording = autoResetEvent2
		System.Collections.Concurrent.ConcurrentQueue`1<ProjectM.VideoRecordingUtility/FrameData> concurrentQueue = new System.Collections.Concurrent.ConcurrentQueue`1<ProjectM.VideoRecordingUtility/FrameData>()

		concurrentQueue..ctor()
		System.Collections.Concurrent.BlockingCollection`1<ProjectM.VideoRecordingUtility/FrameData> blockingCollection = new System.Collections.Concurrent.BlockingCollection`1<ProjectM.VideoRecordingUtility/FrameData>()

		blockingCollection..ctor(concurrentQueue) //(IProducerConsumerCollection`1 collection)
		 += 64
		ProjectM.VideoRecordingUtility._Recording = blockingCollection
		System.Collections.Concurrent.ConcurrentQueue`1<ProjectM.VideoRecordingUtility/AudioData> concurrentQueue2 = new System.Collections.Concurrent.ConcurrentQueue`1<ProjectM.VideoRecordingUtility/AudioData>()

		concurrentQueue2..ctor()
		System.Collections.Concurrent.BlockingCollection`1<ProjectM.VideoRecordingUtility/AudioData> blockingCollection2 = new System.Collections.Concurrent.BlockingCollection`1<ProjectM.VideoRecordingUtility/AudioData>()

		blockingCollection2..ctor(concurrentQueue2) //(IProducerConsumerCollection`1 collection)
		 += 72
		ProjectM.VideoRecordingUtility._Recording = blockingCollection2


