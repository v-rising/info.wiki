Type: VideoRecordingSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.VideoRecordingSystem
	System.Boolean get_IsEncodingVideo()
		System.Boolean _Recording = ProjectM.VideoRecordingUtility._Recording
		return _Recording



	Generated Pseudocode:

	Declaring Type: ProjectM.VideoRecordingSystem
	System.Void OnCreate()
		ulong local1 = 0

		Unity.Entities.World defaultWorld = ProjectM.WorldUtility.DefaultWorld

		ProjectM.Audio.StudioManagerSystem existingSystem = defaultWorld.GetExistingSystem<ProjectM.Audio.StudioManagerSystem>()
		this._StudioManagerSystem = existingSystem
		System.Action action = new System.Action()

		action..ctor(this, {'<OnCreate>b__9_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 80
		ProjectM.VideoRecordingUtility._Recording = action
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VideoRecordingSystem
	System.Void OnUpdate()
		ulong local1 = 0

		System.Boolean isEncodingVideo = this.IsEncodingVideo

		if (isEncodingVideo != False)
		    System.Int32 27 = 27

		    System.Boolean keyDownInt = UnityEngine.Input.GetKeyDownInt(27) //(KeyCode key)

		    if (keyDownInt != False)

		        System.Boolean boolean = this.StopVideoEncoding(True, True) //(Boolean successfull, Boolean aborted)
		    endif
            
		    System.Int32 _FramesToEncode = this._FramesToEncode

		    if (_FramesToEncode <= 0)
                goto INSN_184A964B1
            endif
		    System.Int32 2 = 2

		    System.Double double = System.Math.Round()
		    ulong local12 = 0
		    System.Single local13 = local12 * 100

		    INSN_184A964B1:
		    System.Diagnostics.Stopwatch _EncodingTimer = this._EncodingTimer

		    System.TimeSpan elapsed = _EncodingTimer.Elapsed

		    System.Int32 seconds = .Seconds
		    ulong local19 = 0

		    if (double <= local19)
                goto INSN_184A965EC
            endif

		    System.TimeSpan timeSpan = System.TimeSpan.FromSeconds(0.008437501252046786) //(Double value)

		    System.Int32 hours = .Hours

		    System.Int32 minutes = .Minutes

		    System.Int32 seconds2 = .Seconds

		    System.String string = System.String.Format("{0:D2}:{1:D2}:{2:D2}", hours, minutes, seconds2) //(String format, Object arg0, Object arg1, Object arg2)

		    INSN_184A965EC:

		    System.String string2 = .ToString()

		    System.String string3 = System.String.Concat(string2, "%") //(String str0, String str1)
		    System.Object[] local33 = new System.Object[4]
		    System.Int32 _EncodedFrames = this._EncodedFrames

		    if (local33 == 0)
                goto INSN_184A9667F
            endif

		    if (local33 == 0)
                goto INSN_184A967DB
            endif

		    INSN_184A9667F:
		    local33[0] = local33
		    System.Int32 _FramesToEncode2 = this._FramesToEncode

		    if (_FramesToEncode2 == 0)
                goto INSN_184A966D0
            endif

		    if (_FramesToEncode2 == 0)
                goto INSN_184A967FB
            endif

		    INSN_184A966D0:
		    local33[1] = _FramesToEncode2

		    if (string3 == 0)
                goto INSN_184A96706
            endif

		    if (_FramesToEncode2 == 0)
                goto INSN_184A9681B
            endif

		    INSN_184A96706:
		    local33[2] = string3

		    if (string == 0)
                goto INSN_184A9673C
            endif

		    if (_FramesToEncode2 == 0)
                goto INSN_184A9683B
            endif

		    INSN_184A9673C:
		    local33[3] = string

		    System.String string4 = System.String.Format("[Recording Video] encoded frames: {0}, frames to encode: {1}, percentage: {2}, estimated time remaining: {3}", local33) //(String format, Object[] args)

		    UnityEngine.Debug.Log(string4) //(Object message)
		    System.Int32 _FramesToEncode3 = this._FramesToEncode

		    if (_FramesToEncode3 <= 0)
                goto INSN_184A967AE
            endif
		    ulong local41 = 0

		    System.Boolean boolean2 = this.StopVideoEncoding(True, local41) //(Boolean successfull, Boolean aborted)

		    INSN_184A967AE:
		endif
        
		return
		throw new System.NullReferenceException()

		INSN_184A967DB:

		INSN_184A967FB:

		INSN_184A9681B:

		INSN_184A9683B:



	Generated Pseudocode:

	Declaring Type: ProjectM.VideoRecordingSystem
	System.Void StartVideoEncoding(ProjectM.VideoRecordingUtility/EncodingSettings settings, System.Single videoLength)
		ulong local4 = 0

		System.Int32 width = UnityEngine.Screen.width
		ulong local6 = 0

		System.Int32 height = UnityEngine.Screen.height
		ulong local8 = 0
		this._OriginalResolution = height

		System.Boolean fullScreen = UnityEngine.Screen.fullScreen

		UnityEngine.Screen.SetResolution()
		ulong local14 = 0

		UnityEngine.Camera main = UnityEngine.Camera.main

		UnityEngine.GameObject gameObject = main.gameObject

		ProjectM.FrameRecorder orAdd = ProjectM.FrameRecorder.GetOrAdd(gameObject) //(GameObject gameObject)
		ulong local20 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		orAdd.Resolution.m_RefreshRate = local20
		System.Action`1<UnityEngine.Texture2D> action = new System.Action`1<UnityEngine.Texture2D>()

		action..ctor(this, {'HandleFrameRecorded' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		orAdd.OnFrameRecorded = action
		orAdd.RecordEveryFrame = True

		if (orAdd < 0)
		    action += 1
		endif
        

		if (action == 0)
            goto INSN_184A96C4F
        endif

		INSN_184A96C4F:

		if (action >= 0)
            goto INSN_184A96C7E
        endif
		action += 1

		INSN_184A96C7E:

		if (action == 0)
            goto INSN_184A96C85
        endif

		INSN_184A96C85:
		ulong local32 = 0

		if (videoLength <= local32)
            goto INSN_184A96CC2
        endif
		this._EncodedFrames = 0
		this._FramesToEncode = action

		INSN_184A96CC2:
		System.Diagnostics.Stopwatch _EncodingTimer = this._EncodingTimer

		if (_EncodingTimer != 0)
            goto INSN_184A96D01
        endif
		System.Diagnostics.Stopwatch stopwatch = new System.Diagnostics.Stopwatch()

		stopwatch..ctor()
		this._EncodingTimer = stopwatch
		System.Diagnostics.Stopwatch _EncodingTimer2 = this._EncodingTimer

		INSN_184A96D01:

		_EncodingTimer2.Start()
		ulong local39 = 0

		System.Boolean audioSetup = this.GetAudioSetup()

		System.Boolean boolean = ProjectM.VideoRecordingUtility.InitializeEncoding()

		if (boolean == False)
            goto INSN_184A96F25
        endif

		if (boolean == False)
            goto INSN_184A96F14
        endif
		Stunlock.Fmod.FMOD_AudioRecodingDSP/OnAudioDataCallback onAudioDataCallback = new Stunlock.Fmod.FMOD_AudioRecodingDSP/OnAudioDataCallback()

		onAudioDataCallback..ctor(this, {'SampleAudio' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 8
		Stunlock.Fmod.FMOD_AudioRecodingDSP.OnAudioDataRaw = onAudioDataCallback
		ProjectM.Audio.StudioManagerSystem _StudioManagerSystem = this._StudioManagerSystem
		Stunlock.Fmod.StudioManager StudioManager = _StudioManagerSystem.<StudioManager>k__BackingField

		FMOD.RESULT output = .getOutput()
		System.Int32 4 = 4

		FMOD.RESULT rESULT = .setOutput(4) //(OUTPUTTYPE output)
		ulong local57 = 0

		StudioManager.SetAudioRecordingByPass(local57) //(Boolean value)
		System.Func`1<System.Boolean> <>9__11_0 = ProjectM.VideoRecordingSystem/<>c.<>9__11_0

		if (<>9__11_0 != 0)
            goto INSN_184A96F00
        endif
		ProjectM.VideoRecordingSystem/<>c <>c = ProjectM.VideoRecordingSystem/<>c.<>9
		System.Func`1<System.Boolean> func = new System.Func`1<System.Boolean>()

		func..ctor(<>c, {'<StartVideoEncoding>b__11_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 8
		ProjectM.VideoRecordingSystem/<>c.<>9 = func

		INSN_184A96F00:
		StudioManager.RenderNextAudioFrame = func

		INSN_184A96F14:
		System.Int32 framerate = settings.Framerate

		UnityEngine.Time.captureFramerate = framerate
		ulong local63 = 0

		UnityEngine.AsyncOperation asyncOperation = UnityEngine.Resources.UnloadUnusedAssets()

		INSN_184A96F25:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VideoRecordingSystem
	System.Boolean StopVideoEncoding(System.Boolean successfull, System.Boolean aborted)
		System.Int32 int32 = this._OriginalResolution.y
		ulong local5 = 0
		Unity.Mathematics.int2 _OriginalResolution = this._OriginalResolution

		System.Boolean fullScreen = UnityEngine.Screen.fullScreen
		aborted = fullScreen
		System.Int32 local9 = _OriginalResolution.x

		UnityEngine.Screen.SetResolution(local9, int32, aborted) //(Int32 width, Int32 height, Boolean fullscreen)
		ulong local10 = 0

		UnityEngine.Camera main = UnityEngine.Camera.main

		ProjectM.FrameRecorder component = main.GetComponent<ProjectM.FrameRecorder>()
		ulong local14 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(component, local14) //(Object x, Object y)

		if (boolean != False)

		    UnityEngine.Object.Destroy(component) //(Object obj)
		endif
        
		System.Diagnostics.Stopwatch _EncodingTimer = this._EncodingTimer

		_EncodingTimer.Stop()
		ulong local20 = 0

		UnityEngine.Time.captureFramerate = local20
		ulong local22 = 0

		System.Boolean boolean2 = ProjectM.VideoRecordingUtility.FinishEncoding(local22) //(Action`1 onProgress)
		ulong local24 = 0

		ProjectM.VideoRecordingUtility.Cleanup()
		ProjectM.Audio.StudioManagerSystem _StudioManagerSystem = this._StudioManagerSystem
		Stunlock.Fmod.StudioManager StudioManager = _StudioManagerSystem.<StudioManager>k__BackingField

		StudioManager.SetAudioRecordingByPass(True) //(Boolean value)
		ProjectM.Audio.StudioManagerSystem _StudioManagerSystem2 = this._StudioManagerSystem
		Stunlock.Fmod.StudioManager StudioManager2 = _StudioManagerSystem2.<StudioManager>k__BackingField
		FMOD.System coreSystem = StudioManager2.coreSystem
		FMOD.OUTPUTTYPE _DefaultOutputMode = this._DefaultOutputMode

		FMOD.RESULT rESULT = .setOutput(_DefaultOutputMode) //(OUTPUTTYPE output)
		ProjectM.EncodingFinishedFunc encodingFinished = this.EncodingFinished

		if (encodingFinished == 0)
            goto INSN_184A97183
        endif

		encodingFinished.Invoke(successfull, aborted) //(Boolean successfull, Boolean aborted)

		INSN_184A97183:
		return boolean2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VideoRecordingSystem
	System.Boolean GetAudioSetup(System.UInt32& channels, System.Int32& sampleRate, System.UInt32& dspBufferSize)
		ProjectM.Audio.StudioManagerSystem _StudioManagerSystem = this._StudioManagerSystem
		ulong local5 = 0
		Stunlock.Fmod.StudioManager StudioManager = _StudioManagerSystem.<StudioManager>k__BackingField
		FMOD.System coreSystem = StudioManager.coreSystem
		channels.m_value = local5

		FMOD.RESULT softwareFormat = .getSoftwareFormat(sampleRate, local5, local5) //(Int32& samplerate, SPEAKERMODE& speakermode, Int32& numrawspeakers)

		if (softwareFormat == 0)

		    FMOD.RESULT dSPBufferSize = .getDSPBufferSize(dspBufferSize, local5) //(UInt32& bufferlength, Int32& numbuffers)

		    if (dSPBufferSize == 0)

		        if (local5 <= 9)
		             += constant22

		            System.String string = local11.ToString()
		            local14 = local11

		            System.String string2 = System.String.Concat("Speaker mode ", string, ", only stereo is supportet at the moment") //(String str0, String str1, String str2)

		            UnityEngine.Debug.LogWarning(string2) //(Object message)
		        endif
                
		        System.Int64 local17 = 1
		        return local17
		    endif
            

		    System.String string3 = dSPBufferSize.ToString()
		    local19 = dSPBufferSize
		else
		    dspBufferSize.m_value = local5

		    System.String string4 = softwareFormat.ToString()
		    local21 = softwareFormat
		endif
        

		System.String string5 = System.String.Concat("Unable to execute 'getSoftwareFormat'; ", string4) //(String str0, String str1)

		UnityEngine.Debug.LogWarning(string5) //(Object message)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VideoRecordingSystem
	System.Void HandleFrameRecorded(UnityEngine.Texture2D texture)

		System.Boolean isEncodingVideo = this.IsEncodingVideo

		if (isEncodingVideo != False)

		    System.Boolean boolean = ProjectM.VideoRecordingUtility.EncodeTexture(texture) //(Texture2D tex)

		    if (boolean != False)
		    endif
            
		    ulong local7 = 0
		      = boolean.

		    System.String string = System.String.Concat()

		    UnityEngine.Debug.LogError(string) //(Object message)

		    UnityEngine.Object.Destroy()

		    if (local7 != 0)
                goto INSN_184A96261
            endif
		    ulong local13 = 0

		    System.Boolean boolean2 = .StopVideoEncoding(local13, True) //(Boolean successfull, Boolean aborted)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VideoRecordingSystem
	System.Boolean SampleAudio(System.Single[] buffer, System.Int32 channels)

		System.Boolean boolean = ProjectM.VideoRecordingUtility.EncodeAudio(buffer, channels) //(Single[] audioData, Int32 channels)

		if (boolean != False)
		    return True

		    System.String string = System.String.Concat()

		    UnityEngine.Debug.LogError(string) //(Object message)
		endif
        
		ulong local10 = 0

		System.Boolean boolean2 = ProjectM.VideoRecordingUtility.FinishEncoding(local10) //(Action`1 onProgress)
		ulong local12 = 0
		return local12
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VideoRecordingSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.VideoRecordingSystem
	System.Void <OnCreate>b__9_0()
		ProjectM.Audio.StudioManagerSystem _StudioManagerSystem = this._StudioManagerSystem
		Stunlock.Fmod.StudioManager StudioManager = _StudioManagerSystem.<StudioManager>k__BackingField
		FMOD.System coreSystem = StudioManager.coreSystem

		FMOD.RESULT rESULT = .update()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VideoRecordingSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


