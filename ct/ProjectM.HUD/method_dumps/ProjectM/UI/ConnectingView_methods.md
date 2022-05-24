Type: ConnectingView


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ConnectingView
	System.Void Start()
		UnityEngine.CanvasGroup canvasGroup = this.CanvasGroup
		ulong local2 = 0

		canvasGroup.alpha = 1
		this._ForceShowBackButton = local2
		this._FadeOut = local2
		this._GotoCharacterScreenDone = local2
		ulong local4 = 0

		UnityEngine.SceneManagement.Scene activeScene = UnityEngine.SceneManagement.SceneManager.GetActiveScene()

		System.Int32 buildIndex = .buildIndex

		if (buildIndex == 0)
		    ulong local8 = 0
		    System.Int32 1 = 1

		    UnityEngine.SceneManagement.SceneManager.LoadScene(1, local8) //(Int32 sceneBuildIndex, LoadSceneMode mode)
		endif
        
		ulong local10 = 0

		System.Single unscaledTime = UnityEngine.Time.unscaledTime
		UnityEngine.UI.Button backgroundButton = this.BackgroundButton
		this._ConnectStartedTime = unscaledTime
		this._FramesSinceConnectStarted = local2
		UnityEngine.UI.Button/ButtonClickedEvent m_OnClick = backgroundButton.m_OnClick

		m_OnClick.RemoveAllListeners()
		UnityEngine.UI.Button backgroundButton2 = this.BackgroundButton
		UnityEngine.UI.Button/ButtonClickedEvent m_OnClick2 = backgroundButton2.m_OnClick
		UnityEngine.Events.UnityAction unityAction = new UnityEngine.Events.UnityAction()

		unityAction..ctor(this, {'BackgroundButton_OnClick' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick2.AddListener(unityAction) //(UnityAction call)
		ProjectM.UI.SimpleStunButton backButton = this.BackButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick3 = backButton.m_OnClick

		m_OnClick3.RemoveAllListeners()
		ProjectM.UI.SimpleStunButton backButton2 = this.BackButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick4 = backButton2.m_OnClick
		UnityEngine.Events.UnityAction unityAction2 = new UnityEngine.Events.UnityAction()

		unityAction2..ctor(this, {'BackButton_OnClick' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick4.AddListener(unityAction2) //(UnityAction call)
		ulong local28 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		this._InputSystem = inputSystem
		ProjectM.InputSystem _InputSystem = this._InputSystem
		ulong local31 = 0

		_InputSystem.AddInputContext<ProjectM.UI.ConnectingView>(this, local31) //(TContext inputContext, Int32 order)
		ProjectM.EditorSettings editorSettings = new ProjectM.EditorSettings()

		editorSettings..ctor()
		this._EditorSettings = editorSettings

		ProjectM.GameBootstrap gameBootstrap = UnityEngine.Object.FindObjectOfType<ProjectM.GameBootstrap>()
		this._GameBootstrap = gameBootstrap
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ConnectingView
	System.Void OnDestroy()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		if (_InputSystem != 0)

		    _InputSystem.RemoveInputContext(this) //(IInputContext inputContext)
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ConnectingView
	System.Void BackButton_OnClick()
		System.Int32 2 = 2

		ProjectM.UI.ViewManager.GoToView(2) //(ViewLocation view)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ConnectingView
	System.Void BackgroundButton_OnClick()

		if (this._Ready != False)
		    this._FadeOut = True
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ConnectingView
	System.Void Update()
		ulong local4 = 0
		ulong local5 = 0

		if (this._FadeOut != local4)
		    UnityEngine.CanvasGroup canvasGroup = this.CanvasGroup

		    System.Single alpha = canvasGroup.alpha
		    ulong local9 = 0

		    System.Single unscaledDeltaTime = UnityEngine.Time.unscaledDeltaTime
		    System.Single local11 = unscaledDeltaTime * 0.75

		    canvasGroup.alpha = alpha
		    UnityEngine.CanvasGroup canvasGroup2 = this.CanvasGroup

		    System.Single alpha2 = canvasGroup2.alpha
		    ulong local16 = 0
		    this._FadeOut = local5
		    ulong local18 = 0

		    ProjectM.UI.ViewManager.GoToView(local18) //(ViewLocation view)
		    return
		endif
        
		ulong local19 = 0
		System.String empty = System.String.Empty
		System.Int64 local21 = 0xFFFFFFFF
		System.Int64 local23 = 1

		Unity.Entities.World world = ProjectM.WorldUtility.FindWorld("Client_0", local23) //(String name, Boolean includeInactive)

		if (world == 0)
            goto INSN_1829A99D3
        endif

		ProjectM.ClientBootstrapSystem existingSystem = world.GetExistingSystem<ProjectM.ClientBootstrapSystem>()

		if (existingSystem == 0)
            goto INSN_1829A99FE
        endif
		ProjectM.ClientState clientState = existingSystem.ClientState
		System.Int32 retryAttempts = existingSystem.RetryAttempts

		System.Boolean skipClickToFade = existingSystem.SkipClickToFade
		System.Int32 clientLoadProgress = existingSystem.ClientLoadProgress
		System.Int32 clientLoadProgressMax = existingSystem.ClientLoadProgressMax
		ProjectM.Network.ServerLoadProgress serverLoadProgress = existingSystem.ServerLoadProgress
		Stunlock.Network.ConnectionStatusChangeReason disconnectChangeReason = existingSystem.DisconnectChangeReason
		ProjectM.Network.VersionMismatchError versionMismatchError = existingSystem.VersionMismatchError
		System.String disconnectReasonExtraData = existingSystem.DisconnectReasonExtraData

		if (clientState != 5)
            goto INSN_1829A9A15
        endif
		System.Int32 27 = 27

		System.Boolean keyInt = UnityEngine.Input.GetKeyInt(27) //(KeyCode key)

		if (keyInt == False)
            goto INSN_1829A9AD8
        endif
		this._ForceShowBackButton = True

		INSN_1829A99D3:
		System.Single _ConnectStartedTime = this._ConnectStartedTime
		ulong local41 = 0

		System.Single unscaledTime = UnityEngine.Time.unscaledTime

		if (unscaledTime <= _ConnectStartedTime)
            goto INSN_1829A9A15
        endif

		if (this._FramesSinceConnectStarted <= 60)
            goto INSN_1829A9A15
        endif

		INSN_1829A99FE:
		System.Int64 local43 = 6

		INSN_1829A9A15:
		ProjectM.GameBootstrap _GameBootstrap = this._GameBootstrap
		ulong local47 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_GameBootstrap, local47) //(Object x, Object y)

		if (boolean == False)
            goto INSN_1829A99B3
        endif
		ProjectM.GameBootstrap _GameBootstrap2 = this._GameBootstrap

		System.Boolean shouldHaveDedicatedServerRunning = _GameBootstrap2.ShouldHaveDedicatedServerRunning

		if (shouldHaveDedicatedServerRunning == False)
            goto INSN_1829A99B3
        endif
		ProjectM.GameBootstrap _GameBootstrap3 = this._GameBootstrap

		System.Boolean isDedicatedServerRunning = _GameBootstrap3.IsDedicatedServerRunning

		if (isDedicatedServerRunning != False)
            goto INSN_1829A99B3
        endif
		System.Single _ConnectStartedTime2 = this._ConnectStartedTime
		ulong local56 = 0

		System.Single unscaledTime2 = UnityEngine.Time.unscaledTime

		if (unscaledTime2 <= _ConnectStartedTime2)
            goto INSN_1829A99B3
        endif

		if (this._FramesSinceConnectStarted <= 60)
            goto INSN_1829A99B3
        endif
		System.Int64 local58 = 6

		INSN_1829A9AD8:
		System.Boolean _ForceShowBackButton = this._ForceShowBackButton
		System.Boolean local61 = local58 == 6
		System.Int64 local62 = 1
		ProjectM.UI.SimpleStunButton backButton = this.BackButton

		UnityEngine.GameObject gameObject = backButton.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject, local62) //(GameObject gameObject, Boolean isActive)
		System.Boolean local67 = local58 == 5
		this._Ready = local67

		if (local58 != 5)
            goto INSN_1829A9B47
        endif
		ProjectM.EditorSettings _EditorSettings = this._EditorSettings

		if (_EditorSettings.SkipIntroAnimations == local5)
            goto INSN_1829A9B47
        endif
		this._FadeOut = local62

		INSN_1829A9B47:

		if ( == local5)
            goto INSN_1829A9B5E
        endif

		if (local58 != 5)
            goto INSN_1829A9B5E
        endif
		this._FadeOut = local62

		INSN_1829A9B5E:

		if ( != local5)
            goto INSN_1829A9D2E
        endif
		ulong local69 = 0

		Unity.Entities.World defaultWorld = ProjectM.WorldUtility.DefaultWorld

		Unity.Entities.EntityManager entityManager = defaultWorld.EntityManager
		Unity.Entities.ComponentType[] local73 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'GameConnect' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local73[0] = componentType

		Unity.Entities.EntityQuery entityQuery = .CreateEntityQuery()

		System.Boolean isEmpty = .IsEmpty

		if (isEmpty != False)
            goto INSN_1829A9CD7
        endif

		Unity.Collections.NativeArray`1<ProjectM.GameConnect> nativeArray = .ToComponentDataArray<ProjectM.GameConnect>()

		..ctor()

		INSN_1829A9CD7:
		ulong local91 = 0
		System.Int32 1 = 1

		.Dispose()

		if (local73 != 0)
            goto INSN_1829AA78C
        endif

		INSN_1829A9D2E:

		if (local58 > 8)
            goto INSN_1829A9D6D
        endif
		 += constant98

		.Set()

		INSN_1829A9D6D:
		System.Int64 local95 = 1

		UnityEngine.GameObject gameObject2 = .gameObject

		StunShared.UI.UIHelper.SetActive(gameObject2, local95) //(GameObject gameObject, Boolean isActive)

		System.String string = System.String.Format("({0}/{1})", clientLoadProgress, clientLoadProgressMax) //(String format, Object arg0, Object arg1)

		StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()
		StunLocalization.LocalizedKeyValue[] local107 = new StunLocalization.LocalizedKeyValue[0]
		local107[0] = constant110
		local107[0] = local104
		local107[0] = local105
		local107[0] = local106

		local91.Set()

		[instruction error - managed method being called is null]

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()

		System.Boolean boolean2 = .HasSingleton()

		if (boolean2 == False)
            goto INSN_1829A9F2F
        endif

		T singleton = .GetSingleton()

		INSN_1829A9F2F:

		.Dispose()

		[instruction error - managed method being called is null]

		SingletonAccessor`1<T> singletonAccessor2 = SingletonAccessor`1.Create()

		System.Boolean boolean3 = .HasSingleton()

		.Dispose()

		if (constant128 == 0)
            goto INSN_1829AA059
        endif

		if (boolean3 != False)
            goto INSN_1829AA05D
        endif

		ProjectM.CustomizationBrowser customizationBrowser = StunShared.UI.UIHelper.InstantiatePrefab<ProjectM.CustomizationBrowser>()
		boolean3.m_value = customizationBrowser

		UnityEngine.Transform transform = .transform

		transform.set_position()
		System.Int32 13 = 13

		ProjectM.UI.HUDMenuManager.GoToMenu()
		. = 1
		. = 1
		ulong local129 = 0

		INSN_1829AA059:

		if (local129 == 0)
            goto INSN_1829AA064
        endif

		INSN_1829AA05D:
		. = 1

		INSN_1829AA064:

		_ConnectStartedTime2.Set()

		if (local59 != 17)
            goto INSN_1829AA0EE
        endif

		T value = .Value
		System.Int64 local134 = 0x6E0

		ProjectM.UI.GameHelper.LaunchPasswordProtectedGame()

		INSN_1829AA0EE:

		if (local134 == 13)
            goto INSN_1829AA362
        endif

		if (local134 == 0)
            goto INSN_1829AA2E2
        endif

		if (constant128 >= value)
            goto INSN_1829AA169
        endif
		 += 1
		endwhile
    
		goto INSN_1829AA837
    

		INSN_1829AA169:

		System.Boolean isEmpty2 = .IsEmpty

		if (isEmpty2 != False)
        goto INSN_1829AA210
    endif
		StunLocalization.LocalizedKeyValue[] local139 = new StunLocalization.LocalizedKeyValue[_ConnectStartedTime2]

		StunLocalization.LocalizedKeyValue localizedKeyValue2 = StunLocalization.LocalizedKeyValue.Create()
		local139[0] = constant173
		local139[0] = local142
		local139[0] = local143
		local139[0] = local144
		ulong local145 = 0

		INSN_1829AA210:
		  = new [local145]

		System.String string2 = local146.ToString()
		local148 = local146

		StunLocalization.LocalizedKeyValue localizedKeyValue3 = StunLocalization.LocalizedKeyValue.Create()
		localizedKeyValue2.FloatValue.Format = constant186
		System.String format = localizedKeyValue3.IntValue.Format
		localizedKeyValue2.FloatValue.Format = format
		System.String format2 = localizedKeyValue3.FloatValue.Format
		localizedKeyValue2.FloatValue.Format = format2
		System.Type _ValueType = localizedKeyValue3._ValueType
		localizedKeyValue2.FloatValue.Format = _ValueType

		local58.Set()

		INSN_1829AA2E2:
		StunLocalization.StringValue local156 = localizedKeyValue2.StringValue
		StunLocalization.LocalizedKeyValue[] local157 = new StunLocalization.LocalizedKeyValue[local156]

		StunLocalization.LocalizedKeyValue localizedKeyValue4 = StunLocalization.LocalizedKeyValue.Create()
		local157[0] = constant195
		local157[0] = local160
		local157[0] = local161
		local157[0] = local162

		INSN_1829AA362:

		System.String string3 = System.String.Format("{0}", localizedKeyValue4) //(String format, Object arg0)

		StunLocalization.LocalizedKeyValue localizedKeyValue5 = StunLocalization.LocalizedKeyValue.Create()
		System.String format3 = localizedKeyValue5.IntValue.Format
		System.String format4 = localizedKeyValue5.FloatValue.Format
		System.Type _ValueType2 = localizedKeyValue5._ValueType

		System.String string4 = System.String.Format("{0}", localizedKeyValue5) //(String format, Object arg0)

		StunLocalization.LocalizedKeyValue localizedKeyValue6 = StunLocalization.LocalizedKeyValue.Create()
		System.String format5 = localizedKeyValue6.IntValue.Format
		System.String format6 = localizedKeyValue6.FloatValue.Format
		System.Type _ValueType3 = localizedKeyValue6._ValueType

		[instruction error - managed method being called is null]
		StunLocalization.StringValue local180 = localizedKeyValue2.StringValue
		StunLocalization.LocalizedKeyValue[] local181 = new StunLocalization.LocalizedKeyValue[local180]

		StunLocalization.LocalizedKeyValue localizedKeyValue7 = StunLocalization.LocalizedKeyValue.Create()
		local181[0] = constant220
		local181[0] = local184
		local181[0] = local185
		local181[0] = local186

		if (retryAttempts <= 0)
        goto INSN_1829AA575
    endif

		System.String string5 = System.String.Format("({0}/{1})", localizedKeyValue7, local188) //(String format, Object arg0, Object arg1)

		INSN_1829AA575:

		StunLocalization.LocalizedKeyValue localizedKeyValue8 = StunLocalization.LocalizedKeyValue.Create()
		StunLocalization.StringValue local196 = localizedKeyValue2.StringValue
		StunLocalization.LocalizedKeyValue[] local197 = new StunLocalization.LocalizedKeyValue[local196]
		local197[0] = constant231
		local197[0] = local193
		local197[0] = local194
		local197[0] = local195

		System.String string6 = System.String.Format("{0}", serverLoadProgress) //(String format, Object arg0)

		StunLocalization.LocalizedKeyValue localizedKeyValue9 = StunLocalization.LocalizedKeyValue.Create()

		System.String string7 = System.String.Format()

		StunLocalization.LocalizedKeyValue localizedKeyValue10 = StunLocalization.LocalizedKeyValue.Create()
		System.Int64 local214 = 2
		StunLocalization.LocalizedKeyValue[] local215 = new StunLocalization.LocalizedKeyValue[2]
		local215[0] = constant242
		local215[0] = local203
		local215[0] = local204
		local215[0] = local205
		local215[8] = constant249
		local215[8] = local211
		local215[8] = local212
		local215[8] = local213

		localizedKeyValue2.Set()
		throw new System.NullReferenceException()

		INSN_1829AA78C:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ConnectingView
	System.Void GetConsumedInputs(ProjectM.ControllerType controllerType, ProjectM.InputFlag& keyFlags, ProjectM.AnalogInput& analogFlags)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ConnectingView
	System.Void HandleInput(ProjectM.InputState inputState)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ConnectingView
	System.Void .ctor()

		base..ctor()
		return


