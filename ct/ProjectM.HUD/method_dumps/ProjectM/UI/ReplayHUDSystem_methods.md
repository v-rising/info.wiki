Type: ReplayHUDSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ReplayHUDSystem
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'UICanvasBase' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local1[0] = componentType

		[instruction error - managed method being called is null]

		base.RequireForUpdate()

		base.RequireSingletonForUpdate<ProjectM.Replays.ClientReplayPlayerEnabled>()

		base.RequireSingletonForUpdate<ProjectM.TimeScale>()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		ulong local12 = 0
		this._ClientReplayPlayerEnabledAccessor = constant27

		Unity.Entities.World defaultWorld = ProjectM.WorldUtility.DefaultWorld

		Unity.Entities.EntityManager entityManager2 = defaultWorld.EntityManager

		SingletonAccessor`1<T> singletonAccessor2 = SingletonAccessor`1.Create()
		this._PersistentReplayDataAccessor = constant32
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ReplayHUDSystem
	System.Void OnStopRunning()
		ProjectM.UI.ReplayHUDParent _ReplayParent = this._ReplayParent
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_ReplayParent, local3) //(Object x, Object y)

		if (boolean != False)
		    ulong local5 = 0
		    ProjectM.UI.ReplayHUDParent _ReplayParent2 = this._ReplayParent

		    StunShared.UI.UIHelper.SetActive<ProjectM.UI.ReplayHUDParent>(_ReplayParent2, local5) //(T behaviour, Boolean isActive)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ReplayHUDSystem
	System.Void OnDestroy()
		ProjectM.UI.ReplayHUDParent _ReplayParent = this._ReplayParent
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_ReplayParent, local3) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.ReplayHUDParent _ReplayParent2 = this._ReplayParent

		    UnityEngine.GameObject gameObject = _ReplayParent2.gameObject

		    UnityEngine.Object.Destroy(gameObject) //(Object obj)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ReplayHUDSystem
	System.Void OnUpdate()
		ulong local2 = 0
		ulong local3 = 0
		ProjectM.UI.ReplayHUDParent _ReplayParent = this._ReplayParent
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_ReplayParent, local6) //(Object x, Object y)

		if (boolean != False)

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		    ulong local10 = 0

		    .ScheduleTimeInitialize(this) //(ReplayHUDSystem componentSystem)

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.ReplayHUDSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		    Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.ReplayHUDSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0>(local10, <>OnUpdate_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local10) //(IntPtr markerPtr)

		    if (constant25 != 0)
                goto INSN_18273FBC5
            endif
		endif
        
		ProjectM.UI.ReplayHUDParent _ReplayParent2 = this._ReplayParent
		ulong local21 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Equality(_ReplayParent2, local21) //(Object x, Object y)

		if (boolean2 != False)
            goto INSN_18273FA2A
        endif

		if (this._TimeScaleInitialized != boolean2)
            goto INSN_18273F61B
        endif

		System.Boolean boolean3 = .HasSingleton()

		if (boolean3 == False)
            goto INSN_18273F5A0
        endif

		if (constant36 != 0)
            goto INSN_18273F583
        endif

		INSN_18273F583:

		ProjectM.UI.PersistentReplayData singleton = .GetSingleton()

		TimeControl.SetTimeScale()

		INSN_18273F5A0:
		ulong local26 = 0

		Unity.Entities.World defaultWorld = ProjectM.WorldUtility.DefaultWorld

		Unity.Entities.EntityManager entityManager = defaultWorld.EntityManager

		Unity.Entities.Entity entity = .CreateEntity()
		ulong local32 = 0

		Unity.Entities.World defaultWorld2 = ProjectM.WorldUtility.DefaultWorld

		Unity.Entities.EntityManager entityManager2 = defaultWorld2.EntityManager

		System.Boolean boolean4 = .AddComponent<ProjectM.UI.PersistentReplayData>(entity) //(Entity entity)

		this.SetPersistentTimeScale()
		this._TimeScaleInitialized = True

		INSN_18273F61B:

		System.Boolean boolean5 = .HasSingleton()
		ProjectM.UI.ReplayHUDParent _ReplayParent3 = this._ReplayParent

		StunShared.UI.UIHelper.SetActive<ProjectM.UI.ReplayHUDParent>(_ReplayParent3, boolean5) //(T behaviour, Boolean isActive)

		if (boolean5 == False)
            goto INSN_18273FA2A
        endif
		ProjectM.UI.ReplayHUDParent _ReplayParent4 = this._ReplayParent
		StunShared.UI.Motion2DInOut motions = _ReplayParent4.Motions
		ProjectM.UI.ReplayHUDParent _ReplayParent5 = this._ReplayParent
		UnityEngine.RectTransform bottomBar = _ReplayParent5.BottomBar

		UnityEngine.Vector3 mousePosition = UnityEngine.Input.mousePosition
		System.Single single = mousePosition.z

		System.Boolean boolean6 = UnityEngine.RectTransformUtility.RectangleContainsScreenPoint()

		StunShared.UI.Evaluateable/State state = motions.Evaluate(boolean6) //(Boolean show)
		ProjectM.UI.ReplayHUDParent _ReplayParent6 = this._ReplayParent
		TMPro.TextMeshProUGUI startRecordingButtonText = _ReplayParent6.StartRecordingButtonText

		if (state == 0)
            goto INSN_18273F777
        endif
		 += 8

		INSN_18273F777:
		System.String sTART_RECORDING_TEXT = ProjectM.UI.ReplayHUDSystem.START_RECORDING_TEXT

		startRecordingButtonText.text = sTART_RECORDING_TEXT
		ProjectM.UI.ReplayHUDParent _ReplayParent7 = this._ReplayParent
		TMPro.TextMeshProUGUI recordCameraSweepButtonText = _ReplayParent7.RecordCameraSweepButtonText

		System.Boolean isRecordingCameraSweep = this.IsRecordingCameraSweep()

		if (isRecordingCameraSweep == False)
            goto INSN_18273F812
        endif
		System.String sTOP_SWEEP_RECORDING_TEXT = ProjectM.UI.ReplayHUDSystem.STOP_SWEEP_RECORDING_TEXT

		INSN_18273F812:
		System.String sTART_SWEEP_RECORDING_TEXT = ProjectM.UI.ReplayHUDSystem.START_SWEEP_RECORDING_TEXT

		recordCameraSweepButtonText.text = sTART_SWEEP_RECORDING_TEXT
		ProjectM.UI.ReplayHUDParent _ReplayParent8 = this._ReplayParent
		TMPro.TextMeshProUGUI playbackCameraSweepButtonText = _ReplayParent8.PlaybackCameraSweepButtonText

		System.Boolean isPlayingCameraSweep = this.IsPlayingCameraSweep()

		if (isPlayingCameraSweep == False)
            goto INSN_18273F8AE
        endif
		System.String sTOP_SWEEP_PLAYBACK_TEXT = ProjectM.UI.ReplayHUDSystem.STOP_SWEEP_PLAYBACK_TEXT

		INSN_18273F8AE:
		System.String sTART_SWEEP_PLAYBACK_TEXT = ProjectM.UI.ReplayHUDSystem.START_SWEEP_PLAYBACK_TEXT

		playbackCameraSweepButtonText.text = sTART_SWEEP_PLAYBACK_TEXT

		if (this._PointerDown != False)
            goto INSN_18273FAAE
        endif

		System.Boolean isPaused = this.IsPaused()

		if (isPaused != False)
            goto INSN_18273FA49
        endif
		ProjectM.UI.ReplayHUDParent _ReplayParent9 = this._ReplayParent
		TMPro.TextMeshProUGUI pauseButtonText = _ReplayParent9.PauseButtonText
		System.String pAUSE_TEXT = ProjectM.UI.ReplayHUDSystem.PAUSE_TEXT

		pauseButtonText.text = pAUSE_TEXT

		this.SetPersistentTimeScale()

		T singleton2 = .GetSingleton()
		ProjectM.UI.ReplayHUDParent _ReplayParent10 = this._ReplayParent
		UnityEngine.UI.Slider slider = _ReplayParent10.Slider
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .

		if (_ReplayParent10 != 0)
            goto INSN_18273F9B0
        endif

		slider.set_value()

		INSN_18273FA2A:
		return

		INSN_18273FA49:
		ProjectM.UI.ReplayHUDParent _ReplayParent11 = this._ReplayParent
		TMPro.TextMeshProUGUI pauseButtonText2 = _ReplayParent11.PauseButtonText
		System.String rESUME_TEXT = ProjectM.UI.ReplayHUDSystem.RESUME_TEXT

		pauseButtonText2.text = rESUME_TEXT

		INSN_18273FAAE:
		ProjectM.UI.ReplayHUDParent _ReplayParent12 = this._ReplayParent
		UnityEngine.UI.Image screenshotImage = _ReplayParent12.ScreenshotImage
		ProjectM.UI.ReplayHUDSystem/ReplayPlayerData _Data = this._Data
		ProjectM.UI.ReplayHUDParent _ReplayParent13 = this._ReplayParent
		UnityEngine.UI.Slider slider2 = _ReplayParent13.Slider

		System.Single value = slider2.value
		ProjectM.UI.ReplayHUDSystem/ReplayPlayerData _Data2 = this._Data
		ProjectM.UI.ReplayHUDSystem/Screenshot[] screenshots = _Data2.Screenshots
		System.Int32 length = screenshots.Length
		ProjectM.UI.ReplayHUDSystem/Screenshot screenshot = screenshots[length]

		if (screenshot >= 0)
            goto INSN_18273FBA5
        endif
		endwhile
    
		goto INSN_18273FC22
    

		screenshotImage.sprite = local2

		INSN_18273FBA5:
		System.Collections.Generic.List`1<UnityEngine.Sprite> _Sprites = this._Sprites
		endwhile

		goto INSN_18273FC28

		throw new System.NullReferenceException()

		INSN_18273FBC5:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ReplayHUDSystem
	System.Void Reset(ProjectM.UI.ReplayHUDSystem/ReplayPlayerData data)
		this._Data = data
		System.Collections.Generic.List`1<UnityEngine.Sprite> _Sprites = this._Sprites

		_Sprites.Clear()
		ProjectM.UI.ReplayHUDSystem/ReplayPlayerData _Data = this._Data
		ProjectM.UI.ReplayHUDSystem/Screenshot[] screenshots = _Data.Screenshots
		ulong local5 = 0
		System.Int32 length = screenshots.Length

		if (local5 < length)
		    ProjectM.UI.ReplayHUDSystem/Screenshot screenshot = screenshots[local5]
		    UnityEngine.Texture2D texture = screenshot.Texture

		    System.Int32 width = texture.width
		    UnityEngine.Texture2D texture2 = screenshot.Texture

		    System.Int32 height = texture2.height
		    ulong local12 = 0

		    [instruction error - managed method being called is null]

		    UnityEngine.Sprite sprite = UnityEngine.Sprite.Create()
		    System.Collections.Generic.List`1<UnityEngine.Sprite> _Sprites2 = this._Sprites

		    _Sprites2.Add(sprite) //(T item)
		    local5 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ReplayHUDSystem
	System.Void SetActive(System.Boolean value)
		ProjectM.UI.ReplayHUDParent _ReplayParent = this._ReplayParent

		StunShared.UI.UIHelper.SetActive<ProjectM.UI.ReplayHUDParent>(_ReplayParent, value) //(T behaviour, Boolean isActive)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ReplayHUDSystem
	UnityEngine.Sprite FindSprite()
		ProjectM.UI.ReplayHUDSystem/ReplayPlayerData _Data = this._Data
		ProjectM.UI.ReplayHUDParent _ReplayParent = this._ReplayParent
		UnityEngine.UI.Slider slider = _ReplayParent.Slider

		System.Single value = slider.value
		ProjectM.UI.ReplayHUDSystem/ReplayPlayerData _Data2 = this._Data
		ProjectM.UI.ReplayHUDSystem/Screenshot[] screenshots = _Data2.Screenshots
		System.Int32 length = screenshots.Length
		ProjectM.UI.ReplayHUDSystem/Screenshot screenshot = screenshots[length]

		if (screenshot >= 0)
            goto INSN_18273E3FB
        endif
		endwhile
    
		goto INSN_18273E41F
    
		ulong local10 = 0
		return local10

		INSN_18273E3FB:
		System.Collections.Generic.List`1<UnityEngine.Sprite> _Sprites = this._Sprites

		INSN_18273E41F:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ReplayHUDSystem
	System.Void HandleSliderPointerUp()
		ProjectM.UI.ReplayHUDParent _ReplayParent = this._ReplayParent
		this._PointerDown = False
		UnityEngine.UI.Image screenshotImage = _ReplayParent.ScreenshotImage

		UnityEngine.GameObject gameObject = screenshotImage.gameObject
		ulong local6 = 0

		StunShared.UI.UIHelper.SetActive(gameObject, local6) //(GameObject gameObject, Boolean isActive)
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField
		ProjectM.UI.ReplayHUDParent _ReplayParent2 = this._ReplayParent
		UnityEngine.UI.Slider slider = _ReplayParent2.Slider

		System.Single value = slider.value

		System.String string = System.String.Format()
		ulong local14 = 0

		Commands.TryCommand(string, local14) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ReplayHUDSystem
	System.Void HandleSliderPointerDown()
		ProjectM.UI.ReplayHUDParent _ReplayParent = this._ReplayParent
		this._PointerDown = True
		UnityEngine.UI.Image screenshotImage = _ReplayParent.ScreenshotImage

		UnityEngine.GameObject gameObject = screenshotImage.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject, True) //(GameObject gameObject, Boolean isActive)
		ulong local7 = 0

		TimeControl.SetTimeScale(local7) //(Single newTimeScale)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ReplayHUDSystem
	System.Void HandleToggleRecordingClicked()
		string local1 = "{il2cpp field on {'constant22' (constant value of type Cpp2IL.Core.Analysis.ResultModels.StaticFieldsPtr)}, offset 0x0}" != 0 ? "stopvideorecording" : "startvideorecording"
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField

		Commands.TryCommand(local1, True) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ReplayHUDSystem
	System.Boolean IsPaused()

		ProjectM.TimeScale singleton = .GetSingleton<ProjectM.TimeScale>()
		return True
		ulong local3 = 0
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ReplayHUDSystem
	System.Void HandleTogglePauseClicked()

		ProjectM.TimeScale singleton = .GetSingleton<ProjectM.TimeScale>()
		System.Single _PrePauseTimeScale = this._PrePauseTimeScale

		ProjectM.TimeScale singleton2 = .GetSingleton<ProjectM.TimeScale>()
		this._PrePauseTimeScale = singleton2

		TimeControl.SetTimeScale(_PrePauseTimeScale) //(Single newTimeScale)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ReplayHUDSystem
	System.Boolean IsRecordingCameraSweep()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()

		System.Boolean boolean = .HasSingleton()

		.Dispose()

		if (constant11 == 0)
		    return boolean
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ReplayHUDSystem
	System.Boolean IsPlayingCameraSweep()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()

		System.Boolean boolean = .HasSingleton()

		.Dispose()

		if (constant11 == 0)
		    return boolean
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ReplayHUDSystem
	System.Void HandleToggleSweepRecordingClicked()

		System.Boolean isRecordingCameraSweep = this.IsRecordingCameraSweep()

		if (isRecordingCameraSweep == False)
		    Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField

		    Commands.TryCommand("CameraSweep.StartRecord", True) //(String text, Boolean showInConsole)
		    return
		endif
        
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands2 = Engine.Console.StunConsole.<Commands>k__BackingField

		Commands2.TryCommand("CameraSweep.StopRecord", True) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ReplayHUDSystem
	System.Void HandleToggleSweepPlaybackClicked()

		System.Boolean isPlayingCameraSweep = this.IsPlayingCameraSweep()

		if (isPlayingCameraSweep == False)
		    Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField

		    Commands.TryCommand("CameraSweep.StartPlayback", True) //(String text, Boolean showInConsole)
		    return
		endif
        
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands2 = Engine.Console.StunConsole.<Commands>k__BackingField

		Commands2.TryCommand("CameraSweep.StopPlayback", True) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ReplayHUDSystem
	System.Boolean IsHovered()
		ProjectM.UI.ReplayHUDParent _ReplayParent = this._ReplayParent
		UnityEngine.RectTransform bottomBar = _ReplayParent.BottomBar

		UnityEngine.Vector3 mousePosition = UnityEngine.Input.mousePosition

		System.Boolean boolean = UnityEngine.RectTransformUtility.RectangleContainsScreenPoint()
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ReplayHUDSystem
	System.Single GetPersistentTimeScale()

		if (constant1 == 0)
		endif
        

		ProjectM.UI.PersistentReplayData singleton = .GetSingleton()
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ReplayHUDSystem
	System.Void SetPersistentTimeScale()

		Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		ProjectM.UI.PersistentReplayData singleton = .GetSingleton()

		ProjectM.TimeScale singleton2 = .GetSingleton<ProjectM.TimeScale>()
		ulong local5 = 0

		Unity.Entities.World defaultWorld = ProjectM.WorldUtility.DefaultWorld

		Unity.Entities.EntityManager entityManager = defaultWorld.EntityManager

		.SetComponentData<ProjectM.UI.PersistentReplayData>(singletonEntity, null) //(Entity entity, T componentData)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ReplayHUDSystem
	System.Void .ctor()
		System.Collections.Generic.List`1<UnityEngine.Sprite> list = new System.Collections.Generic.List`1<UnityEngine.Sprite>()

		list..ctor()
		this._Sprites = list

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ReplayHUDSystem
	static System.Void .cctor()
		ProjectM.UI.ReplayHUDSystem.START_RECORDING_TEXT = "Start Recording"
		 += 8
		ProjectM.UI.ReplayHUDSystem.START_RECORDING_TEXT = "Stop Recording"
		 += 16
		ProjectM.UI.ReplayHUDSystem.START_RECORDING_TEXT = "Pause"
		 += 24
		ProjectM.UI.ReplayHUDSystem.START_RECORDING_TEXT = "Resume"
		 += 32
		ProjectM.UI.ReplayHUDSystem.START_RECORDING_TEXT = "Record Sweep"
		 += 40
		ProjectM.UI.ReplayHUDSystem.START_RECORDING_TEXT = "Stop Record"
		 += 48
		ProjectM.UI.ReplayHUDSystem.START_RECORDING_TEXT = "Play Sweep"
		 += 56
		ProjectM.UI.ReplayHUDSystem.START_RECORDING_TEXT = "Stop Sweep"



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ReplayHUDSystem
	System.Void <OnUpdate>b__21_0(Unity.Entities.Entity entity, ProjectM.UI.UICanvasBase canvasBase)
		UnityEngine.RectTransform hUDReplayParent = canvasBase.HUDReplayParent
		ProjectM.UI.ReplayHUDParent replayHUDParent = canvasBase.ReplayHUDParent

		ProjectM.UI.ReplayHUDParent replayHUDParent2 = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.ReplayHUDParent>(replayHUDParent, hUDReplayParent) //(T prefab, RectTransform anchor)
		this._ReplayParent = replayHUDParent2
		ProjectM.UI.ReplayHUDParent _ReplayParent = this._ReplayParent
		UnityEngine.UI.Image screenshotImage = _ReplayParent.ScreenshotImage

		UnityEngine.GameObject gameObject = screenshotImage.gameObject
		ulong local11 = 0

		StunShared.UI.UIHelper.SetActive(gameObject, local11) //(GameObject gameObject, Boolean isActive)
		ProjectM.UI.ReplayHUDParent _ReplayParent2 = this._ReplayParent
		System.Action action = new System.Action()

		action..ctor(this, {'HandleSliderPointerDown' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		_ReplayParent2.OnSliderPointerDown = action
		ProjectM.UI.ReplayHUDParent _ReplayParent3 = this._ReplayParent
		System.Action action2 = new System.Action()

		action2..ctor(this, {'HandleSliderPointerUp' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		_ReplayParent3.OnSliderPointerUp = action2
		ProjectM.UI.ReplayHUDParent _ReplayParent4 = this._ReplayParent
		System.Action action3 = new System.Action()

		action3..ctor(this, {'HandleToggleRecordingClicked' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		_ReplayParent4.OnToggleRecordingClicked = action3
		ProjectM.UI.ReplayHUDParent _ReplayParent5 = this._ReplayParent
		System.Action action4 = new System.Action()

		action4..ctor(this, {'HandleTogglePauseClicked' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		_ReplayParent5.OnTogglePauseClicked = action4
		ProjectM.UI.ReplayHUDParent _ReplayParent6 = this._ReplayParent
		System.Action action5 = new System.Action()

		action5..ctor(this, {'HandleToggleSweepRecordingClicked' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		_ReplayParent6.OnToggleSweepRecordingClicked = action5
		ProjectM.UI.ReplayHUDParent _ReplayParent7 = this._ReplayParent
		System.Action action6 = new System.Action()

		action6..ctor(this, {'HandleToggleSweepPlaybackClicked' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		_ReplayParent7.OnToggleSweepPlaybackClicked = action6
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ReplayHUDSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.UICanvasBase>()
		local5[0] = componentType
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob0_entityQuery = constant36
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local10 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local10, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.ReplayHUDSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local11 = 0
		ulong local12 = 0
		System.Int32 constant42 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant42' (constant value of type System.UInt16)}, local11, local12) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		Unity.Entities.ComponentType[] local14 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.TimeScale>()
		local14[0] = componentType2

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_TimeScale_34 = constant51
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ReplayHUDSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.UICanvasBase>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()


