Type: CharacterCreationMenuMapper


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper
	System.Void GetConsumedInputs(ProjectM.ControllerType controllerType, ProjectM.InputFlag& keyFlags, ProjectM.AnalogInput& analogFlags)
		System.Int64 local4 = 0x7FFFFFFFFFFFFFFF

		if (this._MenuMode == 1)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper
	System.Void HandleInput(ProjectM.InputState inputState)

		if (this._MenuMode == 1)

		    System.Boolean isInputUpInThisContext = inputState.IsInputUpInThisContext(0x40000000) //(InputFlag flag)

		    if (isInputUpInThisContext != False)

		        Unity.Entities.World world = base.World
		        ulong local7 = 0

		        ProjectM.UI.HUDMenuManager.GoToMenu(world, local7) //(World clientWorld, HUDMenuType menu)
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper
	System.Void OnCreate()
		ulong local1 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		this._InputSystem = inputSystem
		Unity.Entities.ComponentType[] local3 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'CharacterCreationMenu' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local3[0] = componentType

		[instruction error - managed method being called is null]
		this._Query = constant33

		base.RequireForUpdate()
		Unity.Entities.ComponentType[] local11 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'LocalUser' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		local11[0] = componentType2

		[instruction error - managed method being called is null]

		base.RequireForUpdate()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._LocalUserAccessor = constant45

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor2 = SingletonAccessor`1.Create()
		this._LocalCharacterAccessor = constant48

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor3 = SingletonAccessor`1.Create()
		this._CreateCharacterEventAccessor = constant51
		System.Collections.Generic.List`1<ProjectM.UI.ImageGridSelectionEntry/Data> list = new System.Collections.Generic.List`1<ProjectM.UI.ImageGridSelectionEntry/Data>()

		list..ctor()
		this._GenderImageEntries = list
		System.Collections.Generic.List`1<ProjectM.UI.ColorGridSelectionEntry/Data> list2 = new System.Collections.Generic.List`1<ProjectM.UI.ColorGridSelectionEntry/Data>()

		list2..ctor()
		this._SkintoneColorEntries = list2
		System.Collections.Generic.List`1<ProjectM.UI.ColorGridSelectionEntry/Data> list3 = new System.Collections.Generic.List`1<ProjectM.UI.ColorGridSelectionEntry/Data>()

		list3..ctor()
		this._EyeColorEntries = list3
		System.Collections.Generic.List`1<ProjectM.UI.ColorGridSelectionEntry/Data> list4 = new System.Collections.Generic.List`1<ProjectM.UI.ColorGridSelectionEntry/Data>()

		list4..ctor()
		this._HairColorEntries = list4

		Unity.Entities.World world = base.World

		ProjectM.UI.UIDataSystem existingSystem = world.GetExistingSystem<ProjectM.UI.UIDataSystem>()
		this._UIDataSystem = existingSystem

		Unity.Entities.World world2 = ProjectM.WorldUtility.FindWorld("Default World", True) //(String name, Boolean includeInactive)

		if (world2 != 0)

		    ProjectM.Auth.SteamPlatformSystem existingSystem2 = world2.GetExistingSystem<ProjectM.Auth.SteamPlatformSystem>()
		endif
        
		this._SteamPlatformSystem = world2
		ulong local38 = 0

		Unity.Mathematics.Random random = ProjectM.RandomHelper.Create()
		this._Random = random
		System.Collections.Generic.List`1<System.String> list5 = new System.Collections.Generic.List`1<System.String>()

		list5..ctor()
		this._NamesTaken = list5
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper
	System.Void OnStartRunning()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		this._QuitByLeave = local1

		UnityEngine.Debug.Log(" -- CharacterCreationMenuMapper - OnStartRunning!") //(Object message)
		this._MenuMode = local2
		ulong local4 = 0

		System.Int64 workingSet = System.Environment.WorkingSet
		this._Target = workingSet
		ulong local6 = 0

		System.Int64 workingSet2 = System.Environment.WorkingSet
		this._InteractBuff = workingSet2

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnStartRunning_LambdaJob0_entityQuery = this.<>OnStartRunning_LambdaJob0_entityQuery
		Unity.Profiling.ProfilerMarker <>OnStartRunning_LambdaJob0_profilerMarker = this.<>OnStartRunning_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		.Execute(this, <>OnStartRunning_LambdaJob0_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant18 == 0)

		    if (local18 != 0)
		        System.UInt32 local21 = local18 - 1
		    endif
            

		    [instruction error - managed method being called is null]
		    ulong local23 = 0

		    .ScheduleTimeInitialize()

		    .CompleteDependency()
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.CharacterCreationMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.CharacterCreationMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob1>(local23, <>OnStartRunning_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		    ulong local29 = 0

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local23) //(IntPtr markerPtr)

		    if (constant31 != 0)
                goto INSN_182707A21
            endif

		    Unity.Entities.World world = .World

		    local18.AddInputContext()
		    . = 0
		    . = 0
		    . = 0

		    local18.Clear()

		    ProjectM.Shared.UserContentFlags userContentFlags = .GetUserContentFlags()

		    Unity.Entities.EntityManager entityManager = .EntityManager

		    ProjectM.Audio.StudioListenerHelper.DisableListener()
		    . = 0
		    return
		    throw new System.NullReferenceException()
		endif
        

		INSN_182707A21:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper
	System.Void GetValidCollectionIndices(System.Collections.Generic.List`1<System.Int32> list, ProjectM.FeaturesCollection collection, ProjectM.Shared.UserContentFlags userContent)
		System.Int32 local4 = userContent.value__

		list.Clear()
		ulong local5 = 0
		ProjectM.Feature[] entries = collection.Entries
		System.Int32 length = entries.Length

		if (local5 < length)
		    ProjectM.Feature feature = entries[local5]
		    ProjectM.Shared.UserContentFlags requirements = feature.Requirements

		    if (requirements == feature.Requirements)

		        list.Add(local5) //(T item)
		    endif
            
		    local5 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper
	System.Void OnDestroy()

		this.DestroyBrowser()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper
	System.Void OnStopRunning()
		ProjectM.InputSystem _InputSystem = this._InputSystem
		ulong local2 = 0

		_InputSystem.RemoveInputContext(this) //(IInputContext inputContext)

		this.DestroyBrowser()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		ProjectM.Audio.StudioListenerHelper.EnableListener(this, entityManager) //(SystemBase systemBase, EntityManager entityManager)

		if (this._HasDeactivatedMainCamera != False)

		    Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    ProjectM.HybridCamera sharedComponentData = .GetSharedComponentData<ProjectM.HybridCamera>()

		    System.Boolean boolean = UnityEngine.Object.op_Inequality()

		    if (boolean == False)

		        if (this._QuitByLeave == boolean)

		            UnityEngine.Debug.LogError("Failed to reactivate main camera after character creation!") //(Object message)
		        else

		            local13.SetActive(True) //(Boolean value)
		        endif
                
		        this._HasDeactivatedMainCamera = False
		    endif
            

		    this.ToggleLight(True) //(Boolean mode)

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager
		    Unity.Entities.Entity _InteractBuff = this._InteractBuff

		    System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.Network.NetworkId>(entityManager3, _InteractBuff, local2) //(EntityManager entityManager, Entity entity, T& component)

		    if (boolean2 == False)
                goto INSN_182707C1A
            endif

		    Unity.Entities.EntityManager entityManager4 = base.EntityManager

		    Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.StopInteractingWithObjectEvent>(entityManager4, local2) //(EntityManager entityManager, T eventData)

		    INSN_182707C1A:
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper
	System.Void CheckDisableCamera()

		if (this._HasDeactivatedMainCamera == False)

		    Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    System.Boolean boolean = .HasComponent<ProjectM.HybridCameraInstancedTag>(singletonEntity) //(Entity entity)

		    if (boolean != False)

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager

		        ProjectM.HybridCamera sharedComponentData = .GetSharedComponentData<ProjectM.HybridCamera>()

		        System.Boolean boolean2 = UnityEngine.Object.op_Implicit()

		        if (boolean2 != False)
		            ulong local15 = 0

		            local10.SetActive(local15) //(Boolean value)
		            this._HasDeactivatedMainCamera = True
		            return
		        endif
                

		        UnityEngine.Debug.LogError("Camera was null in CharacterCreationMenuMapper") //(Object message)
		    endif
            
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper
	System.Void ToggleLight(System.Boolean mode)

		if (this._HasDeactivatedLight == mode)
		    ProjectM.Presentation.MoodManagerComponent instance = ProjectM.Presentation.MoodManagerComponent.Instance
		    ulong local4 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Inequality(instance, local4) //(Object x, Object y)

		    if (boolean == False)

		        if (this._QuitByLeave == boolean)
		            System.Object[] local6 = new System.Object[4]

		            if (local6 != 0)

		                if (local6 == 0)
                            goto INSN_182708E8A
                        endif
		            endif
                    
		            local6[0] = local6

		            if ("MoodManagerComponent" == 0)
                        goto INSN_182708D4A
                    endif

		            if ("MoodManagerComponent" == 0)
                        goto INSN_182708EAA
                    endif

		            INSN_182708D4A:
		            local6[1] = "MoodManagerComponent"

		            if ("MainLight" == 0)
                        goto INSN_182708D8E
                    endif

		            if ("MainLight" == 0)
                        goto INSN_182708ECA
                    endif

		            INSN_182708D8E:
		            local6[2] = "MainLight"

		            if ("CharacterCreationMenuMapper" == 0)
                        goto INSN_182708DD2
                    endif

		            if ("CharacterCreationMenuMapper" == 0)
                        goto INSN_182708EEA
                    endif

		            INSN_182708DD2:
		            local6[3] = "CharacterCreationMenuMapper"

		            System.String string = System.String.Format("Failed to toggle ({0}) {1} {2} in {3}!", local6) //(String format, Object[] args)

		            UnityEngine.Debug.LogError(string) //(Object message)
		        else
		            ProjectM.Presentation.MoodManagerComponent instance2 = ProjectM.Presentation.MoodManagerComponent.Instance
		            UnityEngine.Light mainLight = instance2.MainLight

		            UnityEngine.GameObject gameObject = mainLight.gameObject

		            gameObject.SetActive(mode) //(Boolean value)
		        endif
                
		        this._HasDeactivatedLight = mode
		    endif
            
		    return
		    throw new System.NullReferenceException()

		    INSN_182708E8A:

		    INSN_182708EAA:

		    INSN_182708ECA:

		    INSN_182708EEA:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper
	System.Void DestroyBrowser()
		ProjectM.CustomizationBrowser _CustomizationBrowser = this._CustomizationBrowser
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_CustomizationBrowser, local3) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.CustomizationBrowser _CustomizationBrowser2 = this._CustomizationBrowser

		    UnityEngine.GameObject gameObject = _CustomizationBrowser2.gameObject

		    UnityEngine.Object.Destroy(gameObject) //(Object obj)
		    this._CustomizationBrowser = 0
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper
	System.Void SaveCachedName()
		System.String _CachedName = this._CachedName

		System.Boolean isNullOrWhiteSpace = System.String.IsNullOrWhiteSpace(_CachedName) //(String value)

		if (isNullOrWhiteSpace == False)
		    System.String _CachedName2 = this._CachedName

		    System.String string = _CachedName2.Trim()

		    System.Boolean isNullOrWhiteSpace2 = System.String.IsNullOrWhiteSpace(string) //(String value)

		    if (isNullOrWhiteSpace2 == False)
		        ulong local10 = 0

		        ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		        ProjectM.GameClientSettings gameClient = clientSettings.GameClient
		        System.String _CachedName3 = this._CachedName

		        System.String string2 = _CachedName3.Trim()
		        gameClient.SavedCharacterName = string2
		        ulong local16 = 0

		        ProjectM.ClientSettings clientSettings2 = ProjectM.SettingsManager.ClientSettings
		        ulong local19 = 0
		        System.String localPath = ProjectM.ClientSettings.LocalPath

		        clientSettings2.SaveToPath(localPath, True, local19) //(String path, Boolean removeDefaultValues, Boolean saveWholeFile)
		    endif
            
		    return
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0

		if (this._MenuMode == local1)

		    System.Boolean boolean = .HasSingleton()

		    if (boolean != False)

		        Unity.Entities.World world = base.World
		        ulong local7 = 0

		        ProjectM.UI.HUDMenuManager.GoToMenu(world, local7) //(World clientWorld, HUDMenuType menu)
		    else

		        ProjectM.Shared.UserContentFlags userContentFlags = this.GetUserContentFlags()
		        this._UserContent = userContentFlags

		        Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		        base.CompleteDependency()
		        Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		        Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		        .Execute(this, <>OnUpdate_LambdaJob0_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		        if (constant14 != 0)
                    goto INSN_1827080A3
                endif

		        if (local20 != 0)
		            System.UInt32 local22 = local20 - 1
		        endif
                

		        [instruction error - managed method being called is null]
		        ulong local24 = 0

		        .ScheduleTimeInitialize()

		        .CompleteDependency()
		        Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.CharacterCreationMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		        Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.CharacterCreationMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1>(local24, <>OnUpdate_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local24) //(IntPtr markerPtr)

		        if (constant25 != 0)
                    goto INSN_1827080AE
                endif

		        Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		        Unity.Entities.EntityManager entityManager = .EntityManager

		        System.Boolean boolean2 = .HasComponent<ProjectM.HybridCameraInstancedTag>(singletonEntity) //(Entity entity)

		        if (boolean2 == False)
                    goto INSN_18270801D
                endif

		        Unity.Entities.EntityManager entityManager2 = .EntityManager

		        ProjectM.HybridCamera sharedComponentData = .GetSharedComponentData<ProjectM.HybridCamera>()

		        System.Boolean boolean3 = UnityEngine.Object.op_Implicit()

		        if (boolean3 == False)
                    goto INSN_182707FF1
                endif
		        ulong local45 = 0

		        local40.SetActive(local45) //(Boolean value)
		        . = 1

		        INSN_182707FF1:

		        UnityEngine.Debug.LogError("Camera was null in CharacterCreationMenuMapper") //(Object message)

		        INSN_18270801D:
		        ulong local48 = 0

		        .ToggleLight(local48) //(Boolean mode)

		        if (constant24 == 0)
                    goto INSN_182708087
                endif

		        .SetData()
		    endif
            
		    return

		    INSN_1827080A3:

		    INSN_1827080AE:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper
	System.Void SetDefaultLockIns(ProjectM.UI.CharacterCreationScreen screen, ProjectM.GenderType bodyType)
		System.Int32 local3 = bodyType.value__
		UnityEngine.UI.Toggle bodyTypeLockInToggle = screen.BodyTypeLockInToggle

		bodyTypeLockInToggle.SetIsOnWithoutNotify(True) //(Boolean value)
		UnityEngine.UI.Toggle skintoneLockInToggle = screen.SkintoneLockInToggle
		ulong local8 = 0

		skintoneLockInToggle.SetIsOnWithoutNotify(local8) //(Boolean value)
		UnityEngine.UI.Toggle faceLockInToggle = screen.FaceLockInToggle
		ulong local11 = 0

		faceLockInToggle.SetIsOnWithoutNotify(local11) //(Boolean value)
		UnityEngine.UI.Toggle eyeColorLockInToggle = screen.EyeColorLockInToggle
		ulong local14 = 0

		eyeColorLockInToggle.SetIsOnWithoutNotify(local14) //(Boolean value)
		UnityEngine.UI.Toggle hairLockInToggle = screen.HairLockInToggle
		ulong local17 = 0

		hairLockInToggle.SetIsOnWithoutNotify(local17) //(Boolean value)
		UnityEngine.UI.Toggle hairColorLockInToggle = screen.HairColorLockInToggle
		ulong local20 = 0

		hairColorLockInToggle.SetIsOnWithoutNotify(local20) //(Boolean value)
		UnityEngine.UI.Toggle featuresLockInToggle = screen.FeaturesLockInToggle
		System.Boolean local22 = local3 == 1

		featuresLockInToggle.SetIsOnWithoutNotify(local22) //(Boolean value)
		UnityEngine.UI.Toggle accessiroesLockInToggle = screen.AccessiroesLockInToggle
		ulong local26 = 0

		accessiroesLockInToggle.SetIsOnWithoutNotify(local26) //(Boolean value)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper
	System.Void InitializeMenu(ProjectM.UI.CharacterCreationMenu menu)
		ProjectM.UI.CharacterCreationMenuMapper/<>c__DisplayClass60_0 enumeratorInstance = new ProjectM.UI.CharacterCreationMenuMapper/<>c__DisplayClass60_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this
		enumeratorInstance.menu = menu
		ProjectM.UI.CharacterCreationMenu menu = enumeratorInstance.menu
		ProjectM.UI.CharacterCreationScreen characterCreationScreen = menu.CharacterCreationScreen
		this._CharacterCreationScreen = characterCreationScreen
		ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen = this._CharacterCreationScreen
		ProjectM.CharacterCustomizationSettings customizationSettings = _CharacterCreationScreen.CustomizationSettings
		this._CustomizationSettings = customizationSettings
		ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen2 = this._CharacterCreationScreen
		ProjectM.UI.SimpleStunButton faceLeftButton = _CharacterCreationScreen2.FaceLeftButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick = faceLeftButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction = new UnityEngine.Events.UnityAction()

		unityAction..ctor(this, {'FaceLeft_OnClick' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick.AddListener(unityAction) //(UnityAction call)
		ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen3 = this._CharacterCreationScreen
		ProjectM.UI.SimpleStunButton faceRightButton = _CharacterCreationScreen3.FaceRightButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick2 = faceRightButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction2 = new UnityEngine.Events.UnityAction()

		unityAction2..ctor(this, {'FaceRight_OnClick' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick2.AddListener(unityAction2) //(UnityAction call)
		ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen4 = this._CharacterCreationScreen
		ProjectM.UI.SimpleStunButton hairLeftButton = _CharacterCreationScreen4.HairLeftButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick3 = hairLeftButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction3 = new UnityEngine.Events.UnityAction()

		unityAction3..ctor(this, {'HairLeft_OnClick' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick3.AddListener(unityAction3) //(UnityAction call)
		ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen5 = this._CharacterCreationScreen
		ProjectM.UI.SimpleStunButton hairRightButton = _CharacterCreationScreen5.HairRightButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick4 = hairRightButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction4 = new UnityEngine.Events.UnityAction()

		unityAction4..ctor(this, {'HairRight_OnClick' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick4.AddListener(unityAction4) //(UnityAction call)
		ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen6 = this._CharacterCreationScreen
		ProjectM.UI.SimpleStunButton featuresLeftButton = _CharacterCreationScreen6.FeaturesLeftButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick5 = featuresLeftButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction5 = new UnityEngine.Events.UnityAction()

		unityAction5..ctor(this, {'FeaturesLeft_OnClick' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick5.AddListener(unityAction5) //(UnityAction call)
		ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen7 = this._CharacterCreationScreen
		ProjectM.UI.SimpleStunButton featuresRightButton = _CharacterCreationScreen7.FeaturesRightButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick6 = featuresRightButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction6 = new UnityEngine.Events.UnityAction()

		unityAction6..ctor(this, {'FeaturesRight_OnClick' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick6.AddListener(unityAction6) //(UnityAction call)
		ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen8 = this._CharacterCreationScreen
		ProjectM.UI.SimpleStunButton accessoriesLeftButton = _CharacterCreationScreen8.AccessoriesLeftButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick7 = accessoriesLeftButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction7 = new UnityEngine.Events.UnityAction()

		unityAction7..ctor(this, {'AccessoriesLeft_OnClick' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick7.AddListener(unityAction7) //(UnityAction call)
		ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen9 = this._CharacterCreationScreen
		ProjectM.UI.SimpleStunButton accessoriesRightButton = _CharacterCreationScreen9.AccessoriesRightButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick8 = accessoriesRightButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction8 = new UnityEngine.Events.UnityAction()

		unityAction8..ctor(this, {'AccessoriesRight_OnClick' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick8.AddListener(unityAction8) //(UnityAction call)
		ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen10 = this._CharacterCreationScreen
		ProjectM.UI.SimpleStunButton randomizeButton = _CharacterCreationScreen10.RandomizeButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick9 = randomizeButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction9 = new UnityEngine.Events.UnityAction()

		unityAction9..ctor(this, {'Randomize_OnClick' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick9.AddListener(unityAction9) //(UnityAction call)
		ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen11 = this._CharacterCreationScreen
		ProjectM.UI.SimpleStunButton createButton = _CharacterCreationScreen11.CreateButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick10 = createButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction10 = new UnityEngine.Events.UnityAction()

		unityAction10..ctor(this, {'CreateButton_OnClick' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick10.AddListener(unityAction10) //(UnityAction call)
		ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen12 = this._CharacterCreationScreen
		ProjectM.UI.SimpleStunButton backButton = _CharacterCreationScreen12.BackButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick11 = backButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction11 = new UnityEngine.Events.UnityAction()

		unityAction11..ctor(this, {'BackButton_OnClick' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick11.AddListener(unityAction11) //(UnityAction call)
		ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen13 = this._CharacterCreationScreen
		ProjectM.UI.SimpleStunButton doneButton = _CharacterCreationScreen13.DoneButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick12 = doneButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction12 = new UnityEngine.Events.UnityAction()

		unityAction12..ctor(this, {'DoneButton_OnClick' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick12.AddListener(unityAction12) //(UnityAction call)
		ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen14 = this._CharacterCreationScreen
		ProjectM.UI.SimpleStunButton cancelButton = _CharacterCreationScreen14.CancelButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick13 = cancelButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction13 = new UnityEngine.Events.UnityAction()

		unityAction13..ctor(this, {'CancelButton_OnClick' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick13.AddListener(unityAction13) //(UnityAction call)
		ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen15 = this._CharacterCreationScreen
		UnityEngine.UI.Button responseOkButton = _CharacterCreationScreen15.ResponseOkButton
		UnityEngine.UI.Button/ButtonClickedEvent m_OnClick14 = responseOkButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction14 = new UnityEngine.Events.UnityAction()

		unityAction14..ctor(this, {'ResponseOkButton_OnClick' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick14.AddListener(unityAction14) //(UnityAction call)
		ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen16 = this._CharacterCreationScreen
		ProjectM.UI.SimpleStunButton randomNameButton = _CharacterCreationScreen16.RandomNameButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick15 = randomNameButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction15 = new UnityEngine.Events.UnityAction()

		unityAction15..ctor(this, {'RandomNameButton_OnClick' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick15.AddListener(unityAction15) //(UnityAction call)
		ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen17 = this._CharacterCreationScreen
		ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.ImageGridSelectionEntry,ProjectM.UI.ImageGridSelectionEntry/Data> genderImageSelectionGroup = _CharacterCreationScreen17.GenderImageSelectionGroup

		genderImageSelectionGroup.ResetState()
		ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen18 = this._CharacterCreationScreen
		ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.ColorGridSelectionEntry,ProjectM.UI.ColorGridSelectionEntry/Data> skintoneColorSelectionGroup = _CharacterCreationScreen18.SkintoneColorSelectionGroup

		skintoneColorSelectionGroup.ResetState()
		ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen19 = this._CharacterCreationScreen
		ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.ColorGridSelectionEntry,ProjectM.UI.ColorGridSelectionEntry/Data> eyeColorSelectionGroup = _CharacterCreationScreen19.EyeColorSelectionGroup

		eyeColorSelectionGroup.ResetState()
		ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen20 = this._CharacterCreationScreen
		ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.ColorGridSelectionEntry,ProjectM.UI.ColorGridSelectionEntry/Data> hairColorSelectionGroup = _CharacterCreationScreen20.HairColorSelectionGroup

		hairColorSelectionGroup.ResetState()
		ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen21 = this._CharacterCreationScreen
		ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.ImageGridSelectionEntry,ProjectM.UI.ImageGridSelectionEntry/Data> genderImageSelectionGroup2 = _CharacterCreationScreen21.GenderImageSelectionGroup
		System.Action`1<System.Int32> action = new System.Action`1<System.Int32>()

		action..ctor(this, {'OnGenderChange' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		action. = action
		ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen22 = this._CharacterCreationScreen
		ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.ColorGridSelectionEntry,ProjectM.UI.ColorGridSelectionEntry/Data> skintoneColorSelectionGroup2 = _CharacterCreationScreen22.SkintoneColorSelectionGroup
		System.Action`1<System.Int32> action2 = new System.Action`1<System.Int32>()

		action2..ctor(this, {'OnSkintoneColorChange' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		action2. = action2
		ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen23 = this._CharacterCreationScreen
		ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.ColorGridSelectionEntry,ProjectM.UI.ColorGridSelectionEntry/Data> eyeColorSelectionGroup2 = _CharacterCreationScreen23.EyeColorSelectionGroup
		System.Action`1<System.Int32> action3 = new System.Action`1<System.Int32>()

		action3..ctor(this, {'OnEyeColorChange' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		action3. = action3
		ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen24 = this._CharacterCreationScreen
		ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.ColorGridSelectionEntry,ProjectM.UI.ColorGridSelectionEntry/Data> hairColorSelectionGroup2 = _CharacterCreationScreen24.HairColorSelectionGroup
		System.Action`1<System.Int32> action4 = new System.Action`1<System.Int32>()

		action4..ctor(this, {'OnHairColorChange' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		action4. = action4
		ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen25 = this._CharacterCreationScreen
		ProjectM.UI.MapPanAndZoom dragSpin = _CharacterCreationScreen25.DragSpin
		System.Action`1<UnityEngine.EventSystems.PointerEventData> action5 = new System.Action`1<UnityEngine.EventSystems.PointerEventData>()

		action5..ctor(enumeratorInstance, {'<InitializeMenu>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		dragSpin.OnDrag = action5
		ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen26 = this._CharacterCreationScreen
		ProjectM.UI.MapPanAndZoom dragSpin2 = _CharacterCreationScreen26.DragSpin
		System.Action`1<UnityEngine.EventSystems.PointerEventData> action6 = new System.Action`1<UnityEngine.EventSystems.PointerEventData>()

		action6..ctor(enumeratorInstance, {'<InitializeMenu>b__1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		dragSpin2.OnBeginDrag = action6
		ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen27 = this._CharacterCreationScreen
		ProjectM.UI.MapPanAndZoom dragSpin3 = _CharacterCreationScreen27.DragSpin
		System.Action`1<UnityEngine.EventSystems.PointerEventData> action7 = new System.Action`1<UnityEngine.EventSystems.PointerEventData>()

		action7..ctor(enumeratorInstance, {'<InitializeMenu>b__2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		dragSpin3.OnEndDrag = action7

		if (this._MenuMode == 0)
		    ulong local127 = 0
		    this._FaceIndex = local127
		    this._FeaturesIndex = local127
		endif
        
		ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen28 = this._CharacterCreationScreen
		TMPro.TMP_InputField nameInputField = _CharacterCreationScreen28.NameInputField
		TMPro.TMP_InputField/OnChangeEvent m_OnValueChanged = nameInputField.m_OnValueChanged

		m_OnValueChanged.RemoveAllListeners()
		ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen29 = this._CharacterCreationScreen
		TMPro.TMP_InputField nameInputField2 = _CharacterCreationScreen29.NameInputField
		TMPro.TMP_InputField/OnChangeEvent m_OnValueChanged2 = nameInputField2.m_OnValueChanged
		UnityEngine.Events.UnityAction`1<System.String> unityAction16 = new UnityEngine.Events.UnityAction`1<System.String>()

		unityAction16..ctor(enumeratorInstance, {'<InitializeMenu>b__3' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnValueChanged2.AddListener(unityAction16) //(UnityAction`1 call)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper
	System.Int32 GetValidFeaturesIndex(ProjectM.FeaturesCollection collection, ProjectM.Shared.UserContentFlags userContent, System.Int32 index)
		System.Int32 local4 = userContent.value__
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(collection, local6) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.Feature[] entries = collection.Entries

		    if (entries != 0)
		        System.Int32 length = entries.Length

		        if (length != 0)
		            System.Int32 local10 = length - 1
		            length = index
		            ulong local12 = 0

		            System.Int32 int32 = UnityEngine.Mathf.Clamp(length, local12, local10) //(Int32 value, Int32 min, Int32 max)
		            ulong local14 = 0
		            index = int32
		            ProjectM.Feature[] entries2 = collection.Entries
		            ProjectM.Feature feature = entries2[local14]
		            ProjectM.Shared.UserContentFlags requirements = feature.Requirements
		            System.Int32 local18 = index - 1
		            System.Int32 local19 = requirements.value__
		            if (local19 == requirements) local18 = index
		            local14 += 1
		            index = local18

		            if (local14 > local18)
		            endwhile
                    
		            goto INSN_182705D7A
                    
		            local18 = index
		            return local18

		            INSN_182705D7A:
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper
	System.Int32 GetValidFeaturesCount(ProjectM.FeaturesCollection collection, ProjectM.Shared.UserContentFlags userContent)
		System.Int32 local3 = userContent.value__
		ulong local4 = 0
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(collection, local6) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.Feature[] entries = collection.Entries

		    if (entries != 0)
		        System.Int32 length = entries.Length

		        if (length != 0)

		            while (local4 < length)
		                ProjectM.Feature feature = entries[local4]
		                ProjectM.Shared.UserContentFlags requirements = feature.Requirements
		                local4 += 1
		                System.Int32 1 = 1
		                System.Int32 local12 = requirements.value__
		            endwhile
                    
		            return local4
		            throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper
	ProjectM.Shared.UserContentFlags GetUserContentFlags()

		Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = .HasComponent<ProjectM.Network.User>(singletonEntity) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    ProjectM.Network.User componentData = .GetComponentData<ProjectM.Network.User>()
		    return componentData
		endif
        
		ulong local10 = 0
		return local10



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper
	System.Void TrySetDefaultName()

		if (this._DefaultNameSet == False)
		    ulong local1 = 0
		    this._DefaultNameSet = True

		    ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		    ProjectM.GameClientSettings gameClient = clientSettings.GameClient
		    System.String savedCharacterName = gameClient.SavedCharacterName

		    System.Boolean isNullOrWhiteSpace = System.String.IsNullOrWhiteSpace(savedCharacterName) //(String value)

		    if (isNullOrWhiteSpace != False)
                goto INSN_182708FDA
            endif
		    System.Int32 2 = 2

		    Project.Shared.ValidNameResult validNameResult = Project.Shared.ValidNameChecker.GetValidNameResult(savedCharacterName, 2) //(String name, ValidNameMode nameMode)

		    if (validNameResult != 1)
                goto INSN_182708FDA
            endif
		    ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen = this._CharacterCreationScreen
		    TMPro.TMP_InputField nameInputField = _CharacterCreationScreen.NameInputField

		    nameInputField.text = savedCharacterName
		endif
        
		return

		INSN_182708FDA:

		this.SetRandomName()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper
	System.Void UpdateModel(System.Int32 genderIndex, System.Int32 skintoneColorIndex, System.Int32 faceIndex, System.Int32 eyeColorIndex, System.Int32 hairIndex, System.Int32 hairColorIndex, System.Int32 featuresIndex, System.Int32 accessoryIndex)
		ProjectM.CustomizationBrowser _CustomizationBrowser = this._CustomizationBrowser

		if (_CustomizationBrowser != 0)

		    _CustomizationBrowser.SetData()
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper
	System.Void OnSkintoneColorChange(System.Int32 index)
		this._SkintoneColorIndex = index
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper
	System.Void OnEyeColorChange(System.Int32 index)
		this._EyeColorIndex = index
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper
	System.Void OnHairColorChange(System.Int32 index)
		this._HairColorIndex = index
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper
	System.Void SetSelectionButtonInteractabe(ProjectM.UI.SimpleStunButton button, System.Int32 index, System.Int32 maxValue, ProjectM.UI.CharacterCreationMenuMapper/MinMax minMax)

		if (constant1 == 0)
		    System.Boolean local5 = index > 0

		    button.interactable = local5
		    return
		    return
		endif
        

		if (constant1 == 1)
		    System.Int32 local7 = maxValue - 1
		    System.Boolean local8 = index < local7

		    button.interactable = local8
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper
	System.Void OnGenderChange(System.Int32 genderIndex)

		if (this._SelectedBodyTypeIndex != genderIndex)
		    this._SelectedBodyTypeIndex = genderIndex
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper
	System.Void FaceLeft_OnClick()
		ProjectM.CharacterCustomizationSettings _CustomizationSettings = this._CustomizationSettings

		if (this._SelectedBodyTypeIndex == 0)
		else
		    ProjectM.FeaturesCollection femaleFaces = _CustomizationSettings.FemaleFaces
		endif
        
		System.Int32 _FaceIndex = this._FaceIndex
		ProjectM.Shared.UserContentFlags _UserContent = this._UserContent

		System.Int32 int32 = this.FindPrevValidIndex(femaleFaces, _UserContent, _FaceIndex) //(FeaturesCollection collection, UserContentFlags userContent, Int32 index)
		this._FaceIndex = int32
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper
	System.Void FaceRight_OnClick()
		ProjectM.CharacterCustomizationSettings _CustomizationSettings = this._CustomizationSettings

		if (this._SelectedBodyTypeIndex == 0)
		else
		    ProjectM.FeaturesCollection femaleFaces = _CustomizationSettings.FemaleFaces
		endif
        
		ulong local5 = 0
		System.Int32 _FaceIndex = this._FaceIndex
		ulong local7 = 0
		ProjectM.Feature[] entries = femaleFaces.Entries
		System.Int32 length = entries.Length

		if (local7 < length)
		    System.Int32 local10 = _FaceIndex + 1
		    ProjectM.Feature feature = entries[local10]
		    ProjectM.Shared.UserContentFlags requirements = feature.Requirements
		    System.Int32 local14 = requirements.value__

		    if (local14 != requirements)
		        local5 += 1
		    endwhile
            
		    goto INSN_1827055B0
            
		    this._FaceIndex = local10
		    return

		    INSN_1827055B0:
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper
	System.Void HairLeft_OnClick()
		ProjectM.CharacterCustomizationSettings _CustomizationSettings = this._CustomizationSettings

		if (this._SelectedBodyTypeIndex == 0)
		else
		    ProjectM.FeaturesCollection femaleHairs = _CustomizationSettings.FemaleHairs
		endif
        
		System.Int32 _HairIndex = this._HairIndex
		ProjectM.Shared.UserContentFlags _UserContent = this._UserContent

		System.Int32 int32 = this.FindPrevValidIndex(femaleHairs, _UserContent, _HairIndex) //(FeaturesCollection collection, UserContentFlags userContent, Int32 index)
		this._HairIndex = int32
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper
	System.Void HairRight_OnClick()
		ProjectM.CharacterCustomizationSettings _CustomizationSettings = this._CustomizationSettings

		if (this._SelectedBodyTypeIndex == 0)
		else
		    ProjectM.FeaturesCollection femaleHairs = _CustomizationSettings.FemaleHairs
		endif
        
		ulong local5 = 0
		System.Int32 _HairIndex = this._HairIndex
		ulong local7 = 0
		ProjectM.Feature[] entries = femaleHairs.Entries
		System.Int32 length = entries.Length

		if (local7 < length)
		    System.Int32 local10 = _HairIndex + 1
		    ProjectM.Feature feature = entries[local10]
		    ProjectM.Shared.UserContentFlags requirements = feature.Requirements
		    System.Int32 local14 = requirements.value__

		    if (local14 != requirements)
		        local5 += 1
		    endwhile
            
		    goto INSN_182705E80
            
		    this._HairIndex = local10
		    return

		    INSN_182705E80:
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper
	System.Void FeaturesLeft_OnClick()
		ProjectM.CharacterCustomizationSettings _CustomizationSettings = this._CustomizationSettings

		if (this._SelectedBodyTypeIndex == 0)
		else
		    ProjectM.FeaturesCollection femaleFeatures = _CustomizationSettings.FemaleFeatures
		endif
        
		System.Int32 _FeaturesIndex = this._FeaturesIndex
		ProjectM.Shared.UserContentFlags _UserContent = this._UserContent

		System.Int32 int32 = this.FindPrevValidIndex(femaleFeatures, _UserContent, _FeaturesIndex) //(FeaturesCollection collection, UserContentFlags userContent, Int32 index)
		this._FeaturesIndex = int32
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper
	System.Void FeaturesRight_OnClick()
		ProjectM.CharacterCustomizationSettings _CustomizationSettings = this._CustomizationSettings

		if (this._SelectedBodyTypeIndex == 0)
		else
		    ProjectM.FeaturesCollection femaleFeatures = _CustomizationSettings.FemaleFeatures
		endif
        
		ulong local5 = 0
		System.Int32 _FeaturesIndex = this._FeaturesIndex
		ulong local7 = 0
		ProjectM.Feature[] entries = femaleFeatures.Entries
		System.Int32 length = entries.Length

		if (local7 < length)
		    System.Int32 local10 = _FeaturesIndex + 1
		    ProjectM.Feature feature = entries[local10]
		    ProjectM.Shared.UserContentFlags requirements = feature.Requirements
		    System.Int32 local14 = requirements.value__

		    if (local14 != requirements)
		        local5 += 1
		    endwhile
            
		    goto INSN_1827056C0
            
		    this._FeaturesIndex = local10
		    return

		    INSN_1827056C0:
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper
	System.Void AccessoriesLeft_OnClick()
		ProjectM.CharacterCustomizationSettings _CustomizationSettings = this._CustomizationSettings

		if (this._SelectedBodyTypeIndex == 0)
		else
		    ProjectM.FeaturesCollection femaleAccessories = _CustomizationSettings.FemaleAccessories
		endif
        
		System.Int32 _AccessoriesIndex = this._AccessoriesIndex
		ProjectM.Shared.UserContentFlags _UserContent = this._UserContent

		System.Int32 int32 = this.FindPrevValidIndex(femaleAccessories, _UserContent, _AccessoriesIndex) //(FeaturesCollection collection, UserContentFlags userContent, Int32 index)
		this._AccessoriesIndex = int32
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper
	System.Void AccessoriesRight_OnClick()
		ProjectM.CharacterCustomizationSettings _CustomizationSettings = this._CustomizationSettings

		if (this._SelectedBodyTypeIndex == 0)
		else
		    ProjectM.FeaturesCollection femaleAccessories = _CustomizationSettings.FemaleAccessories
		endif
        
		ulong local5 = 0
		System.Int32 _AccessoriesIndex = this._AccessoriesIndex
		ulong local7 = 0
		ProjectM.Feature[] entries = femaleAccessories.Entries
		System.Int32 length = entries.Length

		if (local7 < length)
		    System.Int32 local10 = _AccessoriesIndex + 1
		    ProjectM.Feature feature = entries[local10]
		    ProjectM.Shared.UserContentFlags requirements = feature.Requirements
		    System.Int32 local14 = requirements.value__

		    if (local14 != requirements)
		        local5 += 1
		    endwhile
            
		    goto INSN_182704B40
            
		    this._AccessoriesIndex = local10
		    return

		    INSN_182704B40:
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper
	System.Void Randomize_OnClick()
		ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen = this._CharacterCreationScreen
		UnityEngine.UI.Toggle bodyTypeLockInToggle = _CharacterCreationScreen.BodyTypeLockInToggle

		if (bodyTypeLockInToggle.m_IsOn != False)
		else
		    Unity.Mathematics.Random _Random = this._Random
		    System.UInt32 local5 = _Random.state
		    _Random += _Random
		    this._Random = local5
		    this._SelectedBodyTypeIndex = _Random
		endif
        
		ProjectM.CharacterCustomizationSettings _CustomizationSettings = this._CustomizationSettings
		ulong local7 = 0

		if (_Random != 0)
            goto INSN_18270818D
        endif

		INSN_18270818D:
		ProjectM.FeaturesCollection femaleFaces = _CustomizationSettings.FemaleFaces
		ProjectM.Feature[] entries = femaleFaces.Entries
		System.Int32 length = entries.Length
		this._FaceIndexMaxValue = length

		if (local7 != 0)
            goto INSN_1827081CF
        endif

		INSN_1827081CF:
		ProjectM.FeaturesCollection femaleHairs = _CustomizationSettings.FemaleHairs
		ProjectM.Feature[] entries2 = femaleHairs.Entries
		System.Int32 length2 = entries2.Length
		this._HairIndexMaxValue = length2

		if (local7 != 0)
            goto INSN_18270820E
        endif

		INSN_18270820E:
		ProjectM.FeaturesCollection femaleFeatures = _CustomizationSettings.FemaleFeatures
		ProjectM.Feature[] entries3 = femaleFeatures.Entries
		System.Int32 length3 = entries3.Length
		this._FeaturesIndexMaxValue = length3

		if (local7 != 0)
            goto INSN_182708251
        endif

		INSN_182708251:
		ProjectM.FeaturesCollection femaleAccessories = _CustomizationSettings.FemaleAccessories
		ProjectM.Feature[] entries4 = femaleAccessories.Entries
		System.Int32 length4 = entries4.Length
		this._AccessoriesIndexMaxValue = length4
		UnityEngine.UI.Toggle skintoneLockInToggle = _CharacterCreationScreen.SkintoneLockInToggle

		if (skintoneLockInToggle.m_IsOn != False)
            goto INSN_1827082F7
        endif
		ProjectM.ColorCollection skintoneColors = _CustomizationSettings.SkintoneColors
		UnityEngine.Color[] colors = skintoneColors.Colors
		System.Int32 length5 = colors.Length
		Unity.Mathematics.Random _Random2 = this._Random
		System.UInt32 local29 = _Random2.state
		System.UInt32 local30 = _Random2.state
		System.UInt32 local31 = local30 * length5
		this._Random = local29
		this._SkintoneColorIndex = local31

		INSN_1827082F7:
		UnityEngine.UI.Toggle faceLockInToggle = _CharacterCreationScreen.FaceLockInToggle

		if (faceLockInToggle.m_IsOn != False)
            goto INSN_182708334
        endif
		ProjectM.Shared.UserContentFlags _UserContent = this._UserContent

		System.Int32 randomValidFeature = this.GetRandomValidFeature(femaleFaces, _UserContent) //(FeaturesCollection collection, UserContentFlags userContent)
		this._FaceIndex = randomValidFeature

		INSN_182708334:
		UnityEngine.UI.Toggle eyeColorLockInToggle = _CharacterCreationScreen.EyeColorLockInToggle

		if (eyeColorLockInToggle.m_IsOn != False)
            goto INSN_1827083B2
        endif
		ProjectM.CharacterCustomizationSettings _CustomizationSettings2 = this._CustomizationSettings
		ProjectM.ColorCollection eyeColors = _CustomizationSettings2.EyeColors
		UnityEngine.Color[] colors2 = eyeColors.Colors
		System.Int32 length6 = colors2.Length
		Unity.Mathematics.Random _Random3 = this._Random
		System.UInt32 local42 = _Random3.state
		System.UInt32 local43 = _Random3.state
		System.UInt32 local44 = local43 * length6
		this._Random = local42
		this._EyeColorIndex = local44

		INSN_1827083B2:
		UnityEngine.UI.Toggle hairLockInToggle = _CharacterCreationScreen.HairLockInToggle

		if (hairLockInToggle.m_IsOn != False)
            goto INSN_1827083EF
        endif
		ProjectM.Shared.UserContentFlags _UserContent2 = this._UserContent

		System.Int32 randomValidFeature2 = this.GetRandomValidFeature(femaleHairs, _UserContent2) //(FeaturesCollection collection, UserContentFlags userContent)
		this._HairIndex = randomValidFeature2

		INSN_1827083EF:
		UnityEngine.UI.Toggle hairColorLockInToggle = _CharacterCreationScreen.HairColorLockInToggle

		if (hairColorLockInToggle.m_IsOn != False)
            goto INSN_18270846F
        endif
		ProjectM.CharacterCustomizationSettings _CustomizationSettings3 = this._CustomizationSettings
		ProjectM.ColorCollection hairColors = _CustomizationSettings3.HairColors
		UnityEngine.Color[] colors3 = hairColors.Colors
		System.Int32 length7 = colors3.Length
		Unity.Mathematics.Random _Random4 = this._Random
		System.UInt32 local55 = _Random4.state
		System.Int32 local56 = length7 * _Random4
		this._Random = local55
		this._HairColorIndex = local56

		INSN_18270846F:
		UnityEngine.UI.Toggle featuresLockInToggle = _CharacterCreationScreen.FeaturesLockInToggle

		if (featuresLockInToggle.m_IsOn != False)
            goto INSN_1827084AC
        endif
		ProjectM.Shared.UserContentFlags _UserContent3 = this._UserContent

		System.Int32 randomValidFeature3 = this.GetRandomValidFeature(femaleFeatures, _UserContent3) //(FeaturesCollection collection, UserContentFlags userContent)
		this._FeaturesIndex = randomValidFeature3

		INSN_1827084AC:
		UnityEngine.UI.Toggle accessiroesLockInToggle = _CharacterCreationScreen.AccessiroesLockInToggle

		if (accessiroesLockInToggle.m_IsOn != False)
            goto INSN_1827084E9
        endif
		ProjectM.Shared.UserContentFlags _UserContent4 = this._UserContent

		System.Int32 randomValidFeature4 = this.GetRandomValidFeature(femaleAccessories, _UserContent4) //(FeaturesCollection collection, UserContentFlags userContent)
		this._AccessoriesIndex = randomValidFeature4

		INSN_1827084E9:
		ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen2 = this._CharacterCreationScreen
		ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.ImageGridSelectionEntry,ProjectM.UI.ImageGridSelectionEntry/Data> genderImageSelectionGroup = _CharacterCreationScreen2.GenderImageSelectionGroup
		System.Int32 _SelectedBodyTypeIndex = this._SelectedBodyTypeIndex

		genderImageSelectionGroup.TrySelectEntry(_SelectedBodyTypeIndex) //(Int32 index)
		ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen3 = this._CharacterCreationScreen
		ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.ColorGridSelectionEntry,ProjectM.UI.ColorGridSelectionEntry/Data> skintoneColorSelectionGroup = _CharacterCreationScreen3.SkintoneColorSelectionGroup
		System.Int32 _SkintoneColorIndex = this._SkintoneColorIndex

		skintoneColorSelectionGroup.TrySelectEntry(_SkintoneColorIndex) //(Int32 index)
		ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen4 = this._CharacterCreationScreen
		ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.ColorGridSelectionEntry,ProjectM.UI.ColorGridSelectionEntry/Data> eyeColorSelectionGroup = _CharacterCreationScreen4.EyeColorSelectionGroup
		System.Int32 _EyeColorIndex = this._EyeColorIndex

		eyeColorSelectionGroup.TrySelectEntry(_EyeColorIndex) //(Int32 index)
		ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen5 = this._CharacterCreationScreen
		ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.ColorGridSelectionEntry,ProjectM.UI.ColorGridSelectionEntry/Data> hairColorSelectionGroup = _CharacterCreationScreen5.HairColorSelectionGroup
		System.Int32 _HairColorIndex = this._HairColorIndex

		hairColorSelectionGroup.TrySelectEntry(_HairColorIndex) //(Int32 index)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper
	System.Int32 GetRandomValidFeature(ProjectM.FeaturesCollection collection, ProjectM.Shared.UserContentFlags userContent)
		System.Int32 local3 = userContent.value__
		System.Collections.Generic.List`1<System.Int32> _ValidIndices = this._ValidIndices

		_ValidIndices.Clear()
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(collection, local6) //(Object x, Object y)

		if (boolean == False)

		    if (collection.Entries != 0)
		        ulong local8 = 0
		        ProjectM.Feature[] entries = collection.Entries
		        System.Int32 length = entries.Length

		        if (local8 < length)
		            ProjectM.Feature feature = entries[local8]
		            ProjectM.Shared.UserContentFlags requirements = feature.Requirements

		            if (requirements == feature.Requirements)
		                System.Collections.Generic.List`1<System.Int32> _ValidIndices2 = this._ValidIndices

		                _ValidIndices2.Add(local8) //(T item)
		            endif
                    
		            local8 += 1
		        endif
                
		        System.Collections.Generic.List`1<System.Int32> _ValidIndices3 = this._ValidIndices
		        System.Int32 _size = _ValidIndices3._size

		        if (_size <= 0)
                    goto INSN_1827059BF
                endif
		        Unity.Mathematics.Random _Random = this._Random
		        System.UInt32 local17 = _Random.state
		        System.UInt32 local18 = _Random.state
		        System.UInt32 local19 = local18 * _size
		        this._Random = local17
		        System.Collections.Generic.List`1<System.Int32> _ValidIndices4 = this._ValidIndices
		        ulong local21 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items = _ValidIndices4._items
		        T t = _items[local19]
		        return t
		    endif
            
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper
	System.Int32 FindNextValidIndex(ProjectM.FeaturesCollection collection, ProjectM.Shared.UserContentFlags userContent, System.Int32 index)
		ulong local4 = 0
		ulong local5 = 0
		ProjectM.Feature[] entries = collection.Entries
		System.Int32 length = entries.Length

		if (local5 < length)
		    System.Int32 local8 = index + 1
		    ProjectM.Feature feature = entries[local8]
		    ProjectM.Shared.UserContentFlags requirements = feature.Requirements
		    System.Int32 local12 = requirements.value__

		    if (local12 != requirements)
		        local4 += 1
		    endwhile
            
		    goto INSN_18270573E
            
		    return local8

		    INSN_18270573E:
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper
	System.Int32 FindPrevValidIndex(ProjectM.FeaturesCollection collection, ProjectM.Shared.UserContentFlags userContent, System.Int32 index)
		ulong local4 = 0
		System.Int32 local5 = userContent.value__
		ProjectM.Feature[] entries = collection.Entries
		System.Int32 length = entries.Length

		if (local4 < length)
		    System.Int32 local8 = index - 1
		    index = length
		    local8 = index
		    ProjectM.Feature feature = entries[local8]
		    ProjectM.Shared.UserContentFlags requirements = feature.Requirements
		    System.Int32 local11 = requirements.value__

		    if (local11 != requirements)
		        local4 += 1
		    endif
            
		    return index
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper
	System.Void RefreshColorEntries(System.Collections.Generic.List`1<ProjectM.UI.ColorGridSelectionEntry/Data> entries, ProjectM.ColorCollection colorCollection, ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.ColorGridSelectionEntry,ProjectM.UI.ColorGridSelectionEntry/Data> selectionGroup, System.Boolean normalizeColors)

		entries.Clear()
		UnityEngine.Color[] colors = colorCollection.Colors
		ulong local6 = 0
		System.Int32 length = colors.Length

		if (local6 < length)
		    local6 += 2
		    local6 += local6

		    if (constant10 != 0)

		        UnityEngine.Color color = .NormalizeColor()
		    endif
            

		    entries.Add()
		    local6 += 1
		endif
        
		ulong local10 = 0

		selectionGroup.Refresh(entries, local10) //(List`1 entries, Boolean selectOnMouseDown)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper
	UnityEngine.Color NormalizeColor(UnityEngine.Color color)

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if ( == 0)

		    if (constant2 <= )
		    else
		    endif
            

		    [instruction error - managed method being called is null]

		    if ( != 0)
                goto INSN_182706AF3
            endif

		    if (constant4 <= constant2)
                goto INSN_182706AF6
            endif

		    INSN_182706AF3:

		    INSN_182706AF6:

		    [instruction error - managed method being called is null]
		    this. = constant7
		    return this



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper
	System.Void CreateButton_OnClick()

		System.Boolean boolean = this.CheckName()

		if (boolean != False)

		    UnityEngine.Debug.Log("SEND EVENT!") //(Object message)
		    ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen = this._CharacterCreationScreen

		    if (_CharacterCreationScreen != 0)
		        TMPro.TMP_InputField nameInputField = _CharacterCreationScreen.NameInputField

		        if (nameInputField != 0)
		            System.String m_Text = nameInputField.m_Text

		            if (m_Text != 0)
                        goto INSN_182705064
                    endif
		        endif
                

		        INSN_182705064:
		        this._CachedName = ""
		        System.String _CachedName = this._CachedName

		        System.String string = _CachedName.Trim()
		        System.String _CachedName2 = this._CachedName

		        System.Boolean isNullOrWhiteSpace = System.String.IsNullOrWhiteSpace(_CachedName2) //(String value)

		        if (isNullOrWhiteSpace != False)
                    goto INSN_182705328
                endif
		        this._WaitingForResponse = True

		        System.Boolean boolean2 = .HasSingleton()

		        if (boolean2 != False)
                    goto INSN_18270510E
                endif

		        Unity.Entities.EntityManager entityManager = base.EntityManager

		        Unity.Entities.Entity entity = this.CreateEntity()

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager

		        System.Boolean boolean3 = this.AddComponent<ProjectM.Network.CreateCharacterCacheData>(entity) //(Entity entity)

		        INSN_18270510E:

		        Unity.Entities.Entity singletonEntity = .GetSingletonEntity()
		        System.Int32 _SkintoneColorIndex = this._SkintoneColorIndex
		        System.Int32 _SelectedBodyTypeIndex = this._SelectedBodyTypeIndex
		        System.Int32 _FaceIndex = this._FaceIndex
		        System.Int32 _EyeColorIndex = this._EyeColorIndex
		        System.Int32 _HairIndex = this._HairIndex
		        System.Int32 _HairColorIndex = this._HairColorIndex
		        System.Int32 _FeaturesIndex = this._FeaturesIndex
		        System.Int32 _AccessoriesIndex = this._AccessoriesIndex

		        Unity.Collections.FixedString64 fixedString64 = Unity.Collections.FixedString64.op_Implicit()
		          = fixedString64.

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager

		        this.SetComponentData<ProjectM.Network.CreateCharacterCacheData>()

		        Unity.Entities.EntityManager entityManager4 = base.EntityManager
		        ProjectM.Network.NetworkId empty = ProjectM.Network.NetworkId.Empty

		        Unity.Entities.Entity entity2 = NetworkEvents.SendEvent<ProjectM.Network.CreateCharacterEvent>()

		        INSN_182705328:
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper
	System.Void DoneButton_OnClick()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		System.Int32 _SkintoneColorIndex = this._SkintoneColorIndex
		System.Int32 _SelectedBodyTypeIndex = this._SelectedBodyTypeIndex
		System.Int32 _FaceIndex = this._FaceIndex
		System.Int32 _EyeColorIndex = this._EyeColorIndex
		System.Int32 _HairIndex = this._HairIndex
		System.Int32 _HairColorIndex = this._HairColorIndex
		System.Int32 _FeaturesIndex = this._FeaturesIndex
		System.Int32 _AccessoriesIndex = this._AccessoriesIndex

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.CustomizeCharacterEvent>()

		Unity.Entities.World world = base.World
		ulong local15 = 0

		ProjectM.UI.HUDMenuManager.GoToMenu(world, local15) //(World clientWorld, HUDMenuType menu)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper
	System.Boolean CheckData()

		System.Boolean boolean = this.CheckName()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper
	System.Boolean CheckName()
		ulong local2 = 0
		ulong local3 = 0
		ulong local4 = 0
		ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen = this._CharacterCreationScreen

		if (_CharacterCreationScreen != 0)
		    TMPro.TMP_InputField nameInputField = _CharacterCreationScreen.NameInputField

		    if (nameInputField != 0)
		    else
		    endif
            
		    ulong local9 = 0

		    Project.Shared.ValidNameResult validNameResult = Project.Shared.ValidNameChecker.GetValidNameResult(local4, local9) //(String name, ValidNameMode nameMode)
		    this._ValidNameResult = validNameResult

		    if (validNameResult != 1)
                goto INSN_182704F30
            endif
		    System.Collections.Generic.List`1<System.String> _NamesTaken = this._NamesTaken

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean = .MoveNext()

		    if (boolean == False)
                goto INSN_182704EB3
            endif
		    System.Int32 3 = 3

		    System.Boolean boolean2 = local2.Equals(local4, 3) //(String value, StringComparison comparisonType)

		    if (boolean2 == False)
                goto INSN_182704E50
            endif
		    this._ValidNameResult = 8
		    ulong local17 = 0
		    local4 += 1

		    INSN_182704EB3:
		    local4 += 1

		    .Dispose()

		    if (constant25 != 0)
                goto INSN_182704F49
            endif

		    if (local4 == 0)
                goto INSN_182704F1D
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 128)
                goto INSN_182704F1D
            endif
		    return local17

		    INSN_182704F1D:
		    return True

		    INSN_182704F30:
		    ulong local20 = 0
		    return local20
		    throw new System.NullReferenceException()

		    INSN_182704F49:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper
	System.Void BackButton_OnClick()
		this._QuitByLeave = True
		System.Int32 2 = 2

		ProjectM.UI.ViewManager.GoToView(2) //(ViewLocation view)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper
	System.Void CancelButton_OnClick()

		Unity.Entities.World world = base.World
		ulong local4 = 0

		ProjectM.UI.HUDMenuManager.GoToMenu(world, local4) //(World clientWorld, HUDMenuType menu)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper
	System.Void ExitMenu()

		Unity.Entities.World world = base.World
		ulong local4 = 0

		ProjectM.UI.HUDMenuManager.GoToMenu(world, local4) //(World clientWorld, HUDMenuType menu)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper
	System.Void ResponseOkButton_OnClick()

		if (this._FailureReason == 2)
		    System.String _CachedName = this._CachedName

		    System.Boolean isNullOrWhiteSpace = System.String.IsNullOrWhiteSpace(_CachedName) //(String value)

		    if (isNullOrWhiteSpace == False)
		        System.Collections.Generic.List`1<System.String> _NamesTaken = this._NamesTaken
		        System.String _CachedName2 = this._CachedName

		        _NamesTaken.Add(_CachedName2) //(T item)
		    endif
            
		    this._FailureReason = 0
		    this._WaitingForResponse = False
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper
	System.Void RandomNameButton_OnClick()

		this.SetRandomName()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper
	System.Void SetRandomName()
		System.Int32 _SelectedBodyTypeIndex = this._SelectedBodyTypeIndex

		if (_SelectedBodyTypeIndex != 0)

		    if (_SelectedBodyTypeIndex == 1)
		        ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen = this._CharacterCreationScreen
		    else
		        ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen2 = this._CharacterCreationScreen
		        UnityEngine.TextAsset randomMaleNames = _CharacterCreationScreen2.RandomMaleNames
		    endif
            
		    ulong local7 = 0
		    ulong local8 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Equality(randomMaleNames, local8) //(Object x, Object y)

		    if (boolean != False)
                goto INSN_182708B1C
            endif

		    System.String text = randomMaleNames.text
		    System.Char[] local12 = new System.Char[2]
		    local12[0] = 10
		    local12[0] = 13

		    System.String[] stringArray = text.Split(local12, local7) //(Char[] separator, StringSplitOptions options)
		    System.Int32 length = stringArray.Length

		    if (length == 0)
                goto INSN_182708B1C
            endif
		    Unity.Mathematics.Random _Random = this._Random
		    System.UInt32 local17 = _Random.state
		    System.UInt32 local18 = _Random.state
		    this._Random = local17
		    System.UInt32 local19 = local18 * length
		    ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen3 = this._CharacterCreationScreen
		    TMPro.TMP_InputField nameInputField = _CharacterCreationScreen3.NameInputField
		    System.String string = stringArray[local19]

		    nameInputField.text = string

		    INSN_182708B1C:
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper
	System.Void .ctor()
		ulong local1 = 0

		[instruction error - managed method being called is null]
		this._InteractBuff = List`1
		System.Collections.Generic.List`1<System.Int32> list = new System.Collections.Generic.List`1<System.Int32>()

		list..ctor()
		this._ValidIndices = list

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper
	System.Void <OnStartRunning>b__50_0(Unity.Entities.Entity entity, ProjectM.UI.CharacterCreationMenu/InitData& initData)
		this._MenuMode = constant1
		Unity.Entities.Entity targetWorkstation = initData.TargetWorkstation
		this._Target = targetWorkstation
		Unity.Entities.Entity interactBuff = initData.InteractBuff
		this._InteractBuff = interactBuff

		Unity.Entities.EntityManager entityManager = base.EntityManager

		.DestroyEntity(entity) //(Entity entity)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper
	System.Void <OnStartRunning>b__50_1(Unity.Entities.Entity entity, ProjectM.CustomizationFeatures& customization)
		ProjectM.UI.UIDataSystem _UIDataSystem = this._UIDataSystem
		Unity.Entities.Entity characterEntity = _UIDataSystem.LocalUser.CharacterEntity

		[instruction error - managed method being called is null]

		if ( == 0)
		    this._SelectedBodyTypeIndex = constant3
		    System.Byte skintoneIndex = customization.SkintoneIndex
		    this._SkintoneColorIndex = skintoneIndex
		    System.Byte faceIndex = customization.FaceIndex
		    this._FaceIndex = faceIndex
		    System.Byte eyeColorIndex = customization.EyeColorIndex
		    this._EyeColorIndex = eyeColorIndex
		    System.Byte hairStyleIndex = customization.HairStyleIndex
		    this._HairIndex = hairStyleIndex
		    System.Byte hairColorIndex = customization.HairColorIndex
		    this._HairColorIndex = hairColorIndex
		    System.Byte featuresIndex = customization.FeaturesIndex
		    this._FeaturesIndex = featuresIndex
		    System.Byte accessoriesIndex = customization.AccessoriesIndex
		    this._AccessoriesIndex = accessoriesIndex
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper
	System.Void <OnUpdate>b__58_0(Unity.Entities.Entity entity, ProjectM.Network.CreateCharacterResponseEvent& response)
		this._FailureReason = constant1

		Unity.Entities.EntityManager entityManager = base.EntityManager

		.DestroyEntity(entity) //(Entity entity)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper
	System.Void <OnUpdate>b__58_1(Unity.Entities.Entity entity, ProjectM.UI.CharacterCreationMenu menu)
		ProjectM.UI.HUDElementType hideHUDElements = menu.HideHUDElements

		ProjectM.UI.HUDElementController.HideElement(hideHUDElements) //(HUDElementType elementType)
		ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen = this._CharacterCreationScreen
		ulong local8 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_CharacterCreationScreen, local8) //(Object x, Object y)

		if (boolean != False)

		    this.InitializeMenu(menu) //(CharacterCreationMenu menu)
		endif
        

		if (this._IsDragging != False)
            goto INSN_18270936D
        endif
		ulong local11 = 0

		System.Single unscaledDeltaTime = UnityEngine.Time.unscaledDeltaTime
		System.Single _RotationSpeed = this._RotationSpeed
		this._RotationX = _RotationSpeed
		System.Single local16 =  / 0.016666668
		ulong local17 = 0

		System.Single single = System.Math.Max(local17, 1) //(Single val1, Single val2)
		this._RotationSpeed = single

		INSN_18270936D:
		ProjectM.CustomizationBrowser _CustomizationBrowser = this._CustomizationBrowser
		ulong local21 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Equality(_CustomizationBrowser, local21) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_182709494
        endif

		ProjectM.CustomizationBrowser customizationBrowser = UnityEngine.Object.FindObjectOfType<ProjectM.CustomizationBrowser>()
		this._CustomizationBrowser = customizationBrowser
		ProjectM.CustomizationBrowser _CustomizationBrowser2 = this._CustomizationBrowser
		ulong local26 = 0

		System.Boolean boolean3 = UnityEngine.Object.op_Equality(_CustomizationBrowser2, local26) //(Object x, Object y)

		if (boolean3 == False)
            goto INSN_182709494
        endif

		UnityEngine.Debug.Log("Instantiate Customization Browser from CharacterCreationMenu!") //(Object message)
		ProjectM.CustomizationBrowser characterCreationScenePrefab = menu.CharacterCreationScenePrefab

		ProjectM.CustomizationBrowser customizationBrowser2 = StunShared.UI.UIHelper.InstantiatePrefab<ProjectM.CustomizationBrowser>(characterCreationScenePrefab) //(T prefab)
		this._CustomizationBrowser = customizationBrowser2
		ProjectM.CustomizationBrowser _CustomizationBrowser3 = this._CustomizationBrowser
		ulong local32 = 0

		UnityEngine.Transform transform = _CustomizationBrowser3.transform

		transform.position = local32

		INSN_182709494:
		ProjectM.CustomizationBrowser _CustomizationBrowser4 = this._CustomizationBrowser
		UnityEngine.GameObject rotationNode = _CustomizationBrowser4.RotationNode
		ulong local37 = 0

		UnityEngine.Transform transform2 = rotationNode.transform
		System.Single _RotationX = this._RotationX
		ulong local40 = 0
		ulong local42 = 0

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Euler(single, local42, _RotationX) //(Single x, Single y, Single z)

		transform2.localRotation = local37
		System.Collections.Generic.List`1<ProjectM.UI.ImageGridSelectionEntry/Data> _GenderImageEntries = this._GenderImageEntries

		_GenderImageEntries.Clear()
		ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen2 = this._CharacterCreationScreen
		ProjectM.SelectableSpriteCollection genderImages = _CharacterCreationScreen2.GenderImages
		ProjectM.SpriteStuff[] sprites = genderImages.Sprites
		System.Int32 length = sprites.Length

		if (local40 >= length)
            goto INSN_1827095BF
        endif
		System.Collections.Generic.List`1<ProjectM.UI.ImageGridSelectionEntry/Data> _GenderImageEntries2 = this._GenderImageEntries
		ProjectM.SpriteStuff spriteStuff = sprites[local40]

		_GenderImageEntries2.Add()
		local40 += 1

		INSN_1827095BF:
		ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen3 = this._CharacterCreationScreen
		ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.ImageGridSelectionEntry,ProjectM.UI.ImageGridSelectionEntry/Data> genderImageSelectionGroup = _CharacterCreationScreen3.GenderImageSelectionGroup
		ulong local57 = 0
		System.Collections.Generic.List`1<ProjectM.UI.ImageGridSelectionEntry/Data> _GenderImageEntries3 = this._GenderImageEntries

		genderImageSelectionGroup.Refresh(_GenderImageEntries3, local57) //(List`1 entries, Boolean selectOnMouseDown)
		ProjectM.CharacterCustomizationSettings _CustomizationSettings = this._CustomizationSettings
		System.Collections.Generic.List`1<ProjectM.UI.ColorGridSelectionEntry/Data> _SkintoneColorEntries = this._SkintoneColorEntries
		ProjectM.ColorCollection skintoneColors = _CustomizationSettings.SkintoneColors
		ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen4 = this._CharacterCreationScreen
		ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.ColorGridSelectionEntry,ProjectM.UI.ColorGridSelectionEntry/Data> skintoneColorSelectionGroup = _CharacterCreationScreen4.SkintoneColorSelectionGroup

		_SkintoneColorEntries.Clear()
		UnityEngine.Color[] colors = skintoneColors.Colors
		System.Int32 length2 = colors.Length

		if (local40 >= length2)
            goto INSN_1827096BD
        endif
		local40 += 2
		local40 += local40

		_SkintoneColorEntries.Add()
		local40 += 1

		INSN_1827096BD:
		ulong local66 = 0

		skintoneColorSelectionGroup.Refresh(_SkintoneColorEntries, local66) //(List`1 entries, Boolean selectOnMouseDown)
		ProjectM.CharacterCustomizationSettings _CustomizationSettings2 = this._CustomizationSettings
		ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen5 = this._CharacterCreationScreen
		ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.ColorGridSelectionEntry,ProjectM.UI.ColorGridSelectionEntry/Data> eyeColorSelectionGroup = _CharacterCreationScreen5.EyeColorSelectionGroup
		ProjectM.ColorCollection eyeColors = _CustomizationSettings2.EyeColors
		System.Collections.Generic.List`1<ProjectM.UI.ColorGridSelectionEntry/Data> _EyeColorEntries = this._EyeColorEntries

		this.RefreshColorEntries(_EyeColorEntries, eyeColors, eyeColorSelectionGroup, local72) //(List`1 entries, ColorCollection colorCollection, GridSelectionGroup`2 selectionGroup, Boolean normalizeColors)
		ProjectM.CharacterCustomizationSettings _CustomizationSettings3 = this._CustomizationSettings
		System.Collections.Generic.List`1<ProjectM.UI.ColorGridSelectionEntry/Data> _HairColorEntries = this._HairColorEntries
		ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen6 = this._CharacterCreationScreen
		ProjectM.ColorCollection hairColors = _CustomizationSettings3.HairColors
		ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.ColorGridSelectionEntry,ProjectM.UI.ColorGridSelectionEntry/Data> hairColorSelectionGroup = _CharacterCreationScreen6.HairColorSelectionGroup

		_HairColorEntries.Clear()
		UnityEngine.Color[] colors2 = hairColors.Colors
		System.Int32 length3 = colors2.Length

		if (local40 >= length3)
            goto INSN_1827097EA
        endif
		local40 += 2
		local40 += local40

		_HairColorEntries.Add()
		local40 += 1

		INSN_1827097EA:
		ulong local80 = 0

		hairColorSelectionGroup.Refresh(_HairColorEntries, local80) //(List`1 entries, Boolean selectOnMouseDown)
		ProjectM.CharacterCustomizationSettings _CustomizationSettings4 = this._CustomizationSettings

		if (this._SelectedBodyTypeIndex != local40)
            goto INSN_182709824
        endif

		INSN_182709824:
		ProjectM.FeaturesCollection femaleFaces = _CustomizationSettings4.FemaleFaces
		ProjectM.Feature[] entries = femaleFaces.Entries
		System.Int32 length4 = entries.Length
		System.Int32 _FaceIndex = this._FaceIndex
		ulong local88 = 0
		this._FaceIndexMaxValue = length4

		System.Int32 int32 = UnityEngine.Mathf.Clamp(_FaceIndex, local88, length4) //(Int32 value, Int32 min, Int32 max)
		ProjectM.Shared.UserContentFlags _UserContent = this._UserContent
		this._FaceIndex = int32

		System.Int32 validFeaturesCount = this.GetValidFeaturesCount(femaleFaces, _UserContent) //(FeaturesCollection collection, UserContentFlags userContent)
		System.Int32 _FaceIndex2 = this._FaceIndex
		ProjectM.Shared.UserContentFlags _UserContent2 = this._UserContent

		System.Int32 validFeaturesIndex = this.GetValidFeaturesIndex(femaleFaces, _UserContent2, _FaceIndex2) //(FeaturesCollection collection, UserContentFlags userContent, Int32 index)
		ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen7 = this._CharacterCreationScreen
		System.Int64 local98 = 2
		StunLocalization.LocalizedKeyValue[] local99 = new StunLocalization.LocalizedKeyValue[2]
		System.Int32 local100 = validFeaturesIndex + 1

		StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()
		local99[0] = constant112
		local99[0] = local104
		local99[0] = local105
		local99[0] = local106
		local100 = validFeaturesCount

		StunLocalization.LocalizedKeyValue localizedKeyValue2 = StunLocalization.LocalizedKeyValue.Create()
		ulong local109 = 0
		local99[8] = constant116
		local99[8] = local110
		local99[8] = local111
		local99[8] = local112

		System.Boolean boolean4 = .Set(local109, local99) //(LocalizationKey key, LocalizedKeyValue[] values)
		ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen8 = this._CharacterCreationScreen
		LocalizedText faceIndexText = _CharacterCreationScreen8.FaceIndexText

		faceIndexText.Set(local109) //(LocalizedString localizedString)
		ProjectM.CharacterCustomizationSettings _CustomizationSettings5 = this._CustomizationSettings

		if (this._SelectedBodyTypeIndex != local40)
            goto INSN_1827099EA
        endif

		INSN_1827099EA:
		ProjectM.FeaturesCollection femaleHairs = _CustomizationSettings5.FemaleHairs
		ProjectM.Feature[] entries2 = femaleHairs.Entries
		System.Int32 length5 = entries2.Length
		System.Int32 _HairIndex = this._HairIndex
		ulong local127 = 0
		this._HairIndexMaxValue = length5

		System.Int32 int322 = UnityEngine.Mathf.Clamp(_HairIndex, local127, length5) //(Int32 value, Int32 min, Int32 max)
		ProjectM.Shared.UserContentFlags _UserContent3 = this._UserContent
		this._HairIndex = int322

		System.Int32 validFeaturesCount2 = this.GetValidFeaturesCount(femaleHairs, _UserContent3) //(FeaturesCollection collection, UserContentFlags userContent)
		System.Int32 _HairIndex2 = this._HairIndex
		ProjectM.Shared.UserContentFlags _UserContent4 = this._UserContent
		validFeaturesCount = validFeaturesCount2

		System.Int32 validFeaturesIndex2 = this.GetValidFeaturesIndex(femaleHairs, _UserContent4, _HairIndex2) //(FeaturesCollection collection, UserContentFlags userContent, Int32 index)
		ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen9 = this._CharacterCreationScreen
		validFeaturesIndex = validFeaturesIndex2
		System.Int64 local137 = 2
		StunLocalization.LocalizedKeyValue[] local138 = new StunLocalization.LocalizedKeyValue[2]
		System.Int32 local139 = validFeaturesIndex + 1

		StunLocalization.LocalizedKeyValue localizedKeyValue3 = StunLocalization.LocalizedKeyValue.Create()
		local138[0] = constant129
		local138[0] = local143
		local138[0] = local144
		local138[0] = local145
		local139 = validFeaturesCount

		StunLocalization.LocalizedKeyValue localizedKeyValue4 = StunLocalization.LocalizedKeyValue.Create()
		ulong local148 = 0
		local138[8] = constant133
		local138[8] = local149
		local138[8] = local150
		local138[8] = local151

		System.Boolean boolean5 = .Set(local148, local138) //(LocalizationKey key, LocalizedKeyValue[] values)
		ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen10 = this._CharacterCreationScreen
		LocalizedText hairIndexText = _CharacterCreationScreen10.HairIndexText

		hairIndexText.Set(local148) //(LocalizedString localizedString)
		ProjectM.CharacterCustomizationSettings _CustomizationSettings6 = this._CustomizationSettings

		if (this._SelectedBodyTypeIndex != local40)
            goto INSN_182709BB0
        endif

		INSN_182709BB0:
		ProjectM.FeaturesCollection femaleFeatures = _CustomizationSettings6.FemaleFeatures
		ProjectM.Feature[] entries3 = femaleFeatures.Entries
		System.Int32 length6 = entries3.Length
		System.Int32 _FeaturesIndex = this._FeaturesIndex
		ulong local166 = 0
		this._FeaturesIndexMaxValue = length6

		System.Int32 int323 = UnityEngine.Mathf.Clamp(_FeaturesIndex, local166, length6) //(Int32 value, Int32 min, Int32 max)
		ProjectM.Shared.UserContentFlags _UserContent5 = this._UserContent
		this._FeaturesIndex = int323

		System.Int32 validFeaturesCount3 = this.GetValidFeaturesCount(femaleFeatures, _UserContent5) //(FeaturesCollection collection, UserContentFlags userContent)
		System.Int32 _FeaturesIndex2 = this._FeaturesIndex
		ProjectM.Shared.UserContentFlags _UserContent6 = this._UserContent
		validFeaturesCount = validFeaturesCount3

		System.Int32 validFeaturesIndex3 = this.GetValidFeaturesIndex(femaleFeatures, _UserContent6, _FeaturesIndex2) //(FeaturesCollection collection, UserContentFlags userContent, Int32 index)
		ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen11 = this._CharacterCreationScreen
		validFeaturesIndex = validFeaturesIndex3
		System.Int64 local176 = 2
		StunLocalization.LocalizedKeyValue[] local177 = new StunLocalization.LocalizedKeyValue[2]
		System.Int32 local178 = validFeaturesIndex + 1

		StunLocalization.LocalizedKeyValue localizedKeyValue5 = StunLocalization.LocalizedKeyValue.Create()
		local177[0] = constant146
		local177[0] = local182
		local177[0] = local183
		local177[0] = local184
		local178 = validFeaturesCount

		StunLocalization.LocalizedKeyValue localizedKeyValue6 = StunLocalization.LocalizedKeyValue.Create()
		ulong local187 = 0
		local177[8] = constant150
		local177[8] = local188
		local177[8] = local189
		local177[8] = local190

		System.Boolean boolean6 = .Set(local187, local177) //(LocalizationKey key, LocalizedKeyValue[] values)
		ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen12 = this._CharacterCreationScreen
		LocalizedText featureIndexText = _CharacterCreationScreen12.FeatureIndexText

		featureIndexText.Set(local187) //(LocalizedString localizedString)
		ProjectM.CharacterCustomizationSettings _CustomizationSettings7 = this._CustomizationSettings

		if (this._SelectedBodyTypeIndex != local40)
            goto INSN_182709D76
        endif

		INSN_182709D76:
		ProjectM.FeaturesCollection femaleAccessories = _CustomizationSettings7.FemaleAccessories
		ProjectM.Feature[] entries4 = femaleAccessories.Entries
		System.Int32 length7 = entries4.Length
		System.Int32 _AccessoriesIndex = this._AccessoriesIndex
		ulong local205 = 0
		this._AccessoriesIndexMaxValue = length7

		System.Int32 int324 = UnityEngine.Mathf.Clamp(_AccessoriesIndex, local205, length7) //(Int32 value, Int32 min, Int32 max)
		ProjectM.Shared.UserContentFlags _UserContent7 = this._UserContent
		this._AccessoriesIndex = int324

		System.Int32 validFeaturesCount4 = this.GetValidFeaturesCount(femaleAccessories, _UserContent7) //(FeaturesCollection collection, UserContentFlags userContent)
		System.Int32 _AccessoriesIndex2 = this._AccessoriesIndex
		ProjectM.Shared.UserContentFlags _UserContent8 = this._UserContent
		validFeaturesCount = validFeaturesCount4

		System.Int32 validFeaturesIndex4 = this.GetValidFeaturesIndex(femaleAccessories, _UserContent8, _AccessoriesIndex2) //(FeaturesCollection collection, UserContentFlags userContent, Int32 index)
		ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen13 = this._CharacterCreationScreen
		validFeaturesIndex = validFeaturesIndex4
		System.Int64 local215 = 2
		StunLocalization.LocalizedKeyValue[] local216 = new StunLocalization.LocalizedKeyValue[2]
		System.Int32 local217 = validFeaturesIndex + 1

		StunLocalization.LocalizedKeyValue localizedKeyValue7 = StunLocalization.LocalizedKeyValue.Create()
		local216[0] = constant163
		local216[0] = local221
		local216[0] = local222
		local216[0] = local223
		local217 = validFeaturesCount

		StunLocalization.LocalizedKeyValue localizedKeyValue8 = StunLocalization.LocalizedKeyValue.Create()
		ulong local226 = 0
		local216[8] = constant167
		local216[8] = local227
		local216[8] = local228
		local216[8] = local229

		System.Boolean boolean7 = .Set(local226, local216) //(LocalizationKey key, LocalizedKeyValue[] values)
		ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen14 = this._CharacterCreationScreen
		LocalizedText accessoryIndexText = _CharacterCreationScreen14.AccessoryIndexText

		accessoryIndexText.Set(local226) //(LocalizedString localizedString)
		ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen15 = this._CharacterCreationScreen
		ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.ImageGridSelectionEntry,ProjectM.UI.ImageGridSelectionEntry/Data> genderImageSelectionGroup2 = _CharacterCreationScreen15.GenderImageSelectionGroup

		if ( >= local40)
            goto INSN_18270A092
        endif

		if (this._MenuMode != local40)
            goto INSN_18270A063
        endif
		Unity.Mathematics.Random _Random = this._Random
		System.UInt32 local238 = _Random.state
		System.UInt32 local239 = _Random.state
		local239 += local239
		this._Random = local238
		ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen16 = this._CharacterCreationScreen
		this._SelectedBodyTypeIndex = local239
		UnityEngine.UI.Toggle bodyTypeLockInToggle = _CharacterCreationScreen16.BodyTypeLockInToggle
		System.Int64 local243 = 1

		bodyTypeLockInToggle.SetIsOnWithoutNotify(local243) //(Boolean value)
		UnityEngine.UI.Toggle skintoneLockInToggle = _CharacterCreationScreen16.SkintoneLockInToggle
		ulong local246 = 0

		skintoneLockInToggle.SetIsOnWithoutNotify(local246) //(Boolean value)
		UnityEngine.UI.Toggle faceLockInToggle = _CharacterCreationScreen16.FaceLockInToggle
		ulong local249 = 0

		faceLockInToggle.SetIsOnWithoutNotify(local249) //(Boolean value)
		UnityEngine.UI.Toggle eyeColorLockInToggle = _CharacterCreationScreen16.EyeColorLockInToggle
		ulong local252 = 0

		eyeColorLockInToggle.SetIsOnWithoutNotify(local252) //(Boolean value)
		UnityEngine.UI.Toggle hairLockInToggle = _CharacterCreationScreen16.HairLockInToggle
		ulong local255 = 0

		hairLockInToggle.SetIsOnWithoutNotify(local255) //(Boolean value)
		UnityEngine.UI.Toggle hairColorLockInToggle = _CharacterCreationScreen16.HairColorLockInToggle
		ulong local258 = 0

		hairColorLockInToggle.SetIsOnWithoutNotify(local258) //(Boolean value)
		UnityEngine.UI.Toggle featuresLockInToggle = _CharacterCreationScreen16.FeaturesLockInToggle

		featuresLockInToggle.SetIsOnWithoutNotify(local239) //(Boolean value)
		UnityEngine.UI.Toggle accessiroesLockInToggle = _CharacterCreationScreen16.AccessiroesLockInToggle
		ulong local263 = 0

		accessiroesLockInToggle.SetIsOnWithoutNotify(local263) //(Boolean value)
		ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen17 = this._CharacterCreationScreen

		INSN_18270A063:
		ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.ImageGridSelectionEntry,ProjectM.UI.ImageGridSelectionEntry/Data> genderImageSelectionGroup3 = _CharacterCreationScreen17.GenderImageSelectionGroup
		System.Int32 _SelectedBodyTypeIndex = this._SelectedBodyTypeIndex

		genderImageSelectionGroup3.TrySelectEntry(_SelectedBodyTypeIndex) //(Int32 index)
		ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen18 = this._CharacterCreationScreen

		INSN_18270A092:
		ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.ColorGridSelectionEntry,ProjectM.UI.ColorGridSelectionEntry/Data> skintoneColorSelectionGroup2 = _CharacterCreationScreen18.SkintoneColorSelectionGroup

		if ( >= local40)
            goto INSN_18270A0EA
        endif

		if (this._MenuMode != local40)
            goto INSN_18270A0CB
        endif
		this._SkintoneColorIndex = local40
		ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.ColorGridSelectionEntry,ProjectM.UI.ColorGridSelectionEntry/Data> skintoneColorSelectionGroup3 = _CharacterCreationScreen18.SkintoneColorSelectionGroup

		INSN_18270A0CB:
		System.Int32 _SkintoneColorIndex = this._SkintoneColorIndex

		skintoneColorSelectionGroup3.TrySelectEntry(_SkintoneColorIndex) //(Int32 index)
		ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen19 = this._CharacterCreationScreen

		INSN_18270A0EA:
		ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.ColorGridSelectionEntry,ProjectM.UI.ColorGridSelectionEntry/Data> eyeColorSelectionGroup2 = _CharacterCreationScreen19.EyeColorSelectionGroup

		if ( >= local40)
            goto INSN_18270A142
        endif

		if (this._MenuMode != local40)
            goto INSN_18270A123
        endif
		this._EyeColorIndex = local40
		ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.ColorGridSelectionEntry,ProjectM.UI.ColorGridSelectionEntry/Data> eyeColorSelectionGroup3 = _CharacterCreationScreen19.EyeColorSelectionGroup

		INSN_18270A123:
		System.Int32 _EyeColorIndex = this._EyeColorIndex

		eyeColorSelectionGroup3.TrySelectEntry(_EyeColorIndex) //(Int32 index)
		ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen20 = this._CharacterCreationScreen

		INSN_18270A142:
		ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.ColorGridSelectionEntry,ProjectM.UI.ColorGridSelectionEntry/Data> hairColorSelectionGroup2 = _CharacterCreationScreen20.HairColorSelectionGroup

		if ( >= local40)
            goto INSN_18270A196
        endif

		if (this._MenuMode != local40)
            goto INSN_18270A17B
        endif
		this._HairColorIndex = local40
		ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.ColorGridSelectionEntry,ProjectM.UI.ColorGridSelectionEntry/Data> hairColorSelectionGroup3 = _CharacterCreationScreen20.HairColorSelectionGroup

		INSN_18270A17B:
		System.Int32 _HairColorIndex = this._HairColorIndex

		hairColorSelectionGroup3.TrySelectEntry(_HairColorIndex) //(Int32 index)

		INSN_18270A196:

		if (this._DefaultNameSet != local40)
            goto INSN_18270A25B
        endif
		ulong local279 = 0
		this._DefaultNameSet = True

		ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		ProjectM.GameClientSettings gameClient = clientSettings.GameClient
		System.String savedCharacterName = gameClient.SavedCharacterName

		System.Boolean isNullOrWhiteSpace = System.String.IsNullOrWhiteSpace(savedCharacterName) //(String value)

		if (isNullOrWhiteSpace != False)
            goto INSN_18270A251
        endif
		System.Int32 2 = 2

		Project.Shared.ValidNameResult validNameResult = Project.Shared.ValidNameChecker.GetValidNameResult(savedCharacterName, 2) //(String name, ValidNameMode nameMode)

		if (validNameResult != 1)
            goto INSN_18270A251
        endif
		ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen21 = this._CharacterCreationScreen
		TMPro.TMP_InputField nameInputField = _CharacterCreationScreen21.NameInputField

		nameInputField.text = savedCharacterName

		INSN_18270A251:
		ulong local290 = 0

		this.SetRandomName()

		INSN_18270A25B:
		ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen22 = this._CharacterCreationScreen
		ProjectM.CreateCharacterFailureReason _FailureReason = this._FailureReason

		if (_CharacterCreationScreen22 == 0)
            goto INSN_18270A2B7
        endif

		if (_CharacterCreationScreen22 == 0)
            goto INSN_18270A29E
        endif

		if (_FailureReason == 1)
            goto INSN_18270A285
        endif
		ulong local294 = 0

		INSN_18270A285:
		LocalizedText responseText = _CharacterCreationScreen22.ResponseText

		INSN_18270A29E:
		LocalizedText responseText2 = _CharacterCreationScreen22.ResponseText

		INSN_18270A2B7:
		LocalizedText responseText3 = _CharacterCreationScreen22.ResponseText

		responseText3.Set(local290) //(LocalizationKey localizationKey)
		UnityEngine.RectTransform _ResponsePopup = _CharacterCreationScreen22._ResponsePopup

		UnityEngine.GameObject gameObject = _ResponsePopup.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject, local294) //(GameObject gameObject, Boolean isActive)
		ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen23 = this._CharacterCreationScreen
		ProjectM.UI.SimpleStunButton createButton = _CharacterCreationScreen23.CreateButton

		System.Boolean boolean8 = this.CheckName()

		if (boolean8 == False)
            goto INSN_18270A332
        endif
		System.Boolean local310 = this._WaitingForResponse == local40

		INSN_18270A332:

		createButton.interactable = local310
		ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen24 = this._CharacterCreationScreen
		UnityEngine.RectTransform nameRect = _CharacterCreationScreen24.NameRect
		System.Boolean local314 = this._MenuMode == local40
		ulong local315 = 0

		StunShared.UI.UIHelper.SetActive(nameRect, local314) //(RectTransform transform, Boolean isActive)
		ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen25 = this._CharacterCreationScreen
		RandomLocalizationKeys randomLocalizationKeys = _CharacterCreationScreen25.RandomLocalizationKeys
		LocalizedText nameResultText = _CharacterCreationScreen25.NameResultText
		Project.Shared.ValidNameResult _ValidNameResult = this._ValidNameResult

		System.Boolean boolean9 = randomLocalizationKeys.TryGetLocalizationKey(_ValidNameResult, local315) //(ValidNameResult nameResult, LocalizationKey& key)

		StunShared.UI.UIHelper.SetActive<LocalizedText>(nameResultText, boolean9) //(T behaviour, Boolean isActive)
		ulong local322 = 0

		System.Boolean isEmpty = nameResultText.IsEmpty

		if (isEmpty != False)
            goto INSN_18270A3F5
        endif
		ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen26 = this._CharacterCreationScreen
		LocalizedText nameResultText2 = _CharacterCreationScreen26.NameResultText

		nameResultText2.Set(local322) //(LocalizationKey localizationKey)

		INSN_18270A3F5:
		ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen27 = this._CharacterCreationScreen
		ProjectM.UI.SimpleStunButton createButton2 = _CharacterCreationScreen27.CreateButton
		System.Boolean local329 = this._MenuMode == local40

		StunShared.UI.UIHelper.SetActive(createButton2, local329) //(MonoBehaviour behaviour, Boolean isActive)
		ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen28 = this._CharacterCreationScreen
		ProjectM.UI.SimpleStunButton backButton = _CharacterCreationScreen28.BackButton
		System.Boolean local333 = this._MenuMode == local40

		StunShared.UI.UIHelper.SetActive(backButton, local333) //(MonoBehaviour behaviour, Boolean isActive)
		ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen29 = this._CharacterCreationScreen
		ProjectM.UI.SimpleStunButton doneButton = _CharacterCreationScreen29.DoneButton
		System.Boolean local337 = this._MenuMode == 1

		StunShared.UI.UIHelper.SetActive(doneButton, local337) //(MonoBehaviour behaviour, Boolean isActive)
		ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen30 = this._CharacterCreationScreen
		ProjectM.UI.SimpleStunButton cancelButton = _CharacterCreationScreen30.CancelButton
		System.Boolean local341 = this._MenuMode == 1

		StunShared.UI.UIHelper.SetActive(cancelButton, local341) //(MonoBehaviour behaviour, Boolean isActive)
		ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen31 = this._CharacterCreationScreen
		UnityEngine.UI.Toggle bodyTypeLockInToggle2 = _CharacterCreationScreen31.BodyTypeLockInToggle



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.CharacterCreationMenu/InitData>()
		local5[0] = componentType
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		ulong local8 = 0
		ulong local9 = 0
		ulong local10 = 0
		System.Int32 constant36 = 1
		this.<>OnStartRunning_LambdaJob0_entityQuery = constant35

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnStartRunning_LambdaJob0", {'constant36' (constant value of type System.UInt16)}, local8, local10) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnStartRunning_LambdaJob0_profilerMarker = intPtr
		Unity.Entities.EntityQueryDesc[] local12 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local12[0] = entityQueryDesc2
		Unity.Entities.ComponentType[] local15 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CustomizationFeatures>()
		local15[0] = componentType2
		entityQueryDesc2.All = local15

		[instruction error - managed method being called is null]
		this.<>OnStartRunning_LambdaJob1_entityQuery = constant55
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local20 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local20, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.CharacterCreationMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local21 = 0
		ulong local22 = 0
		System.Int32 constant61 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnStartRunning_LambdaJob1", {'constant61' (constant value of type System.UInt16)}, local21, local22) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnStartRunning_LambdaJob1_profilerMarker = intPtr2
		Unity.Entities.EntityQueryDesc[] local24 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc3 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc3..ctor()
		local24[0] = entityQueryDesc3
		Unity.Entities.ComponentType[] local27 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Network.CreateCharacterResponseEvent>()
		local27[0] = componentType3
		entityQueryDesc3.All = local27

		[instruction error - managed method being called is null]
		ulong local30 = 0
		ulong local31 = 0
		System.Int32 constant80 = 1
		this.<>OnUpdate_LambdaJob0_entityQuery = constant79

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant80' (constant value of type System.UInt16)}, local30, local31) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr3
		Unity.Entities.EntityQueryDesc[] local33 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc4 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc4..ctor()
		local33[0] = entityQueryDesc4
		Unity.Entities.ComponentType[] local36 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.CharacterCreationMenu>()
		local36[0] = componentType4
		entityQueryDesc4.All = local36

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob1_entityQuery = constant99
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local41 = 0

		jobChunkRunWithoutJobSystemDelegate2..ctor(local41, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.CharacterCreationMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local42 = 0
		ulong local43 = 0
		System.Int32 constant105 = 1

		System.IntPtr intPtr4 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob1", {'constant105' (constant value of type System.UInt16)}, local42, local43) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob1_profilerMarker = intPtr4
		Unity.Entities.ComponentType[] local45 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.HybridCameraData>()
		local45[0] = componentType5

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_HybridCameraData_15 = constant114
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnStartRunning_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.CharacterCreationMenu/InitData>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnStartRunning_LambdaJob1_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.CustomizationFeatures>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Network.CreateCharacterResponseEvent>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob1_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.CharacterCreationMenu>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()


