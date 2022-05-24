Type: ClientChatSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClientChatSystem
	System.Void OnCreate()
		ulong local1 = 0

		..ctor(4, 4) //(Int32 initialCapacity, Allocator allocator)
		this._CachedTeamsChecked = local1
		ProjectM.UI.ClientChatSystem/ChatFocusedInputContext chatFocusedInputContext = new ProjectM.UI.ClientChatSystem/ChatFocusedInputContext()

		chatFocusedInputContext..ctor()
		this.FocusedInputContext = chatFocusedInputContext
		ProjectM.UI.ClientChatSystem/ChatHoveredInputContext chatHoveredInputContext = new ProjectM.UI.ClientChatSystem/ChatHoveredInputContext()

		chatHoveredInputContext..ctor()
		this.HoveredInputContext = chatHoveredInputContext

		Unity.Entities.World world = base.World

		ProjectM.UI.UIDataSystem existingSystem = world.GetExistingSystem<ProjectM.UI.UIDataSystem>()
		this._UIDataSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.PrefabCollectionSystem existingSystem2 = world2.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem2

		Unity.Entities.World world3 = base.World

		ProjectM.Network.NetworkIdSystem existingSystem3 = world3.GetExistingSystem<ProjectM.Network.NetworkIdSystem>()
		this._NetworkIdSystem = existingSystem3

		Unity.Entities.World world4 = base.World

		ProjectM.Auth.SteamPlatformSystem existingSystem4 = world4.GetExistingSystem<ProjectM.Auth.SteamPlatformSystem>()
		this._SteamPlatformSystem = existingSystem4
		ulong local18 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		this._InputSystem = inputSystem
		System.Collections.Generic.List`1<ProjectM.UI.ChatEntry> list = new System.Collections.Generic.List`1<ProjectM.UI.ChatEntry>()

		list..ctor()
		this._ChatMessages = list
		this._DefaultMode = 4

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this.ServerGameBalanceSettings = constant39
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClientChatSystem
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClientChatSystem
	System.Void OnStopRunning()

		this.OnInputFocusLoss()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClientChatSystem
	System.Boolean IsInTeam()
		ProjectM.UI.UIDataSystem _UIDataSystem = this._UIDataSystem
		ulong local2 = 0

		System.Boolean hasLocalCharacter = .HasLocalCharacter

		if (hasLocalCharacter == False)
		    return hasLocalCharacter
		endif
        
		Unity.Collections.NativeList`1<Unity.Entities.Entity> _CachedTeamsChecked = this._CachedTeamsChecked

		ProjectM.TeamCheckerMain teamCheckerMain = ProjectM.TeamCheckerMain.Create()
		Unity.Collections.NativeList`1<Unity.Entities.Entity> _TeamsChecked = teamCheckerMain._TeamsChecked

		Unity.Entities.EntityManager entityManager = base.EntityManager
		ProjectM.UI.UIDataSystem _UIDataSystem2 = this._UIDataSystem

		ProjectM.Team componentData = .GetComponentData<ProjectM.Team>()
		  = componentData.

		System.Boolean boolean = .TryGetClanEntity()
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClientChatSystem
	System.Void OnUpdate()
		ulong local2 = 0
		ulong local3 = 0
		System.Int32 88 = 88
		ProjectM.UI.ClientChatSystem/<>c__DisplayClass24_0 enumeratorInstance = new ProjectM.UI.ClientChatSystem/<>c__DisplayClass24_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this

		ProjectM.UI.TextFilterer textFilterer = ProjectM.UI.TextFilterer.Create()
		enumeratorInstance.textFilterer = constant44

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local12 = 0

		.ScheduleTimeInitialize(this, enumeratorInstance) //(ClientChatSystem componentSystem, <>c__DisplayClass24_0 displayClass)

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>UpdateFilteredNames_entityQuery = this.<>UpdateFilteredNames_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_UpdateFilteredNames.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>UpdateFilteredNames_profilerMarker = this.<>UpdateFilteredNames_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_UpdateFilteredNames>(local12, <>UpdateFilteredNames_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		System.Int64 local20 = 1
		ulong local21 = 0

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local12) //(IntPtr markerPtr)

		if (constant52 == 0)

		    if (local20 != 0)
		        System.UInt32 local23 = local20 - 1
		    endif
            

		    .WriteToDisplayClass(enumeratorInstance) //(<>c__DisplayClass24_0 displayClass)

		    System.Boolean boolean = UnityEngine.Object.op_Equality()

		    if (boolean != False)
                goto INSN_1810FDABC
            endif

		    System.Boolean boolean2 = .HasSingleton()

		    if (boolean2 == False)
                goto INSN_1810FCBBA
            endif

		    ProjectM.ServerGameBalanceSettings singleton = .GetSingleton()

		    INSN_1810FCBBA:
		    ulong local34 = 0

		    System.Boolean boolean3 = UnityEngine.Object.op_Equality()

		    if (boolean3 == False)
                goto INSN_1810FCEE7
            endif
		      = boolean3.
		      = local34.
		      = local34.

		    ProjectM.UI.HUDChatWindow hUDChatWindow = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.HUDChatWindow>()

		    s_RunWithoutJobSystemDelegateFieldNoBurst.Initialize()

		    UnityEngine.GameObject gameObject = s_RunWithoutJobSystemDelegateFieldNoBurst.gameObject
		    ulong local41 = 0

		    StunShared.UI.UIHelper.SetActive(gameObject, local41) //(GameObject gameObject, Boolean isActive)
		    System.IntPtr delegate_trampoline = s_RunWithoutJobSystemDelegateFieldNoBurst.delegate_trampoline
		    System.Int32 1 = 1

		    delegate_trampoline.lineLimit = 1
		      = delegate_trampoline.

		    delegate_trampoline.RemoveAllListeners()
		      = delegate_trampoline.
		    UnityEngine.Events.UnityAction`1<System.String> unityAction = new UnityEngine.Events.UnityAction`1<System.String>()

		    unityAction..ctor()

		    gameObject.AddListener(unityAction) //(UnityAction`1 call)
		      = delegate_trampoline.

		    gameObject.RemoveAllListeners()
		      = delegate_trampoline.
		    UnityEngine.Events.UnityAction`1<System.String> unityAction2 = new UnityEngine.Events.UnityAction`1<System.String>()

		    unityAction2..ctor()

		    gameObject.AddListener(unityAction2) //(UnityAction`1 call)
		      = delegate_trampoline.

		    gameObject.RemoveAllListeners()
		      = delegate_trampoline.
		    UnityEngine.Events.UnityAction`1<System.String> unityAction3 = new UnityEngine.Events.UnityAction`1<System.String>()

		    unityAction3..ctor()

		    gameObject.AddListener(unityAction3) //(UnityAction`1 call)
		      = delegate_trampoline.

		    gameObject.RemoveAllListeners()
		      = delegate_trampoline.
		    UnityEngine.Events.UnityAction`1<System.String> unityAction4 = new UnityEngine.Events.UnityAction`1<System.String>()

		    unityAction4..ctor()

		    gameObject.AddListener(unityAction4) //(UnityAction`1 call)
		      = delegate_trampoline.

		    gameObject.RemoveAllListeners()
		      = delegate_trampoline.
		    UnityEngine.Events.UnityAction`1<System.String> unityAction5 = new UnityEngine.Events.UnityAction`1<System.String>()

		    unityAction5..ctor()

		    delegate_trampoline.AddListener(unityAction5) //(UnityAction`1 call)

		    INSN_1810FCEE7:

		    System.Boolean hasLocalUser = delegate_trampoline.HasLocalUser

		    if (hasLocalUser == False)
                goto INSN_1810FDABC
            endif

		    delegate_trampoline.Clear()
		    System.Int64 local56 = 4

		    delegate_trampoline.Add(local56) //(T item)

		    if ( == 0)
                goto INSN_1810FCF8F
            endif
		    ulong local57 = 0

		    ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		    ProjectM.InterfaceSettings interface = clientSettings.Interface

		    if (interface.ShowGlobalChat == False)
                goto INSN_1810FCF8F
            endif
		    ulong local60 = 0

		    local57.Add(local60) //(T item)

		    INSN_1810FCF8F:

		    System.Boolean isInTeam = .IsInTeam()

		    if (isInTeam == False)
                goto INSN_1810FCFBE
            endif
		    System.Int64 local63 = 2

		    .Add(local63) //(T item)

		    INSN_1810FCFBE:

		    Unity.Entities.EntityManager entityManager = .EntityManager

		    ProjectM.Network.User componentData = .GetComponentData<ProjectM.Network.User>()
		      = componentData.

		    if (componentData == 0)
                goto INSN_1810FD02F
            endif
		    System.Int64 local67 = 5

		    .Add(local67) //(T item)

		    INSN_1810FD02F:
		    ProjectM.Network.NetworkId empty = ProjectM.Network.NetworkId.Empty

		    System.Boolean boolean4 = .Equals(empty) //(NetworkId other)

		    if (boolean4 != False)
                goto INSN_1810FD092
            endif
		    System.Int64 local71 = 3

		    .Add(local71) //(T item)

		    INSN_1810FD092:

		    System.Boolean boolean5 = .Contains(local71) //(T item)

		    if (boolean5 != False)
                goto INSN_1810FD0DC
            endif

		    if ( > 0)
                goto INSN_1810FD0D2
            endif
		    ulong local73 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()

		    INSN_1810FD0D2:
		      = delegate_trampoline.
		      = boolean5.

		    INSN_1810FD0DC:

		    UnityEngine.GameObject gameObject2 = local73.gameObject

		    System.Boolean activeSelf = gameObject2.activeSelf
		    enumeratorInstance.currentlyActive = activeSelf
		    enumeratorInstance.newState = local21

		    [instruction error - managed method being called is null]
		    ulong local79 = 0

		    .ScheduleTimeInitialize()

		    .CompleteDependency()

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    .Execute()
		    local20 += 1
		    ulong local85 = 0

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local79) //(IntPtr markerPtr)

		    if (unityAction5 != 0)
                goto INSN_1810FDAE8
            endif

		    if (local20 == 0)
                goto INSN_1810FD1F9
            endif
		    System.UInt32 local87 = local20 - 1

		    INSN_1810FD1F9:

		    .WriteToDisplayClass(enumeratorInstance) //(<>c__DisplayClass24_0 displayClass)
		    ulong local89 = 0

		    System.Single time = UnityEngine.Time.time

		    if (enumeratorInstance.newState != 0)
                goto INSN_1810FD256
            endif

		    UnityEngine.GameObject gameObject3 = local89.gameObject

		    System.Boolean activeSelf2 = gameObject3.activeSelf

		    if (activeSelf2 != False)
                goto INSN_1810FD256
            endif
		    enumeratorInstance.newState = 2

		    INSN_1810FD256:
		    ProjectM.UI.ChatWindowState newState = enumeratorInstance.newState

		    .UpdateNewState(newState) //(ChatWindowState newState)

		    if (enumeratorInstance.currentlyActive != False)
                goto INSN_1810FD272
            endif

		    INSN_1810FD272:
		      = activeSelf2.

		    UnityEngine.RectTransform rectTransform = .rectTransform

		    UnityEngine.Vector3 mousePosition = UnityEngine.Input.mousePosition

		    System.Boolean boolean6 = UnityEngine.RectTransformUtility.RectangleContainsScreenPoint()

		    if (boolean6 != False)
                goto INSN_1810FD395
            endif

		    rectTransform.RemoveInputContext()

		    if (boolean6 != True)
                goto INSN_1810FD3DB
            endif
		      = boolean6.

		    System.Single alpha = rectTransform.alpha

		    Unity.Core.TimeData time2 = .Time
		    System.Single deltaTime = time2.DeltaTime

		    System.Single single = Unity.Mathematics.math.min(1, deltaTime) //(Single x, Single y)

		    INSN_1810FD395:

		    Unity.Entities.World world = .World

		    .AddInputContext()

		    INSN_1810FD3DB:

		    if (world != 2)
                goto INSN_1810FD511
            endif
		    ulong local116 = 0

		    System.Single time3 = UnityEngine.Time.time

		    if (time3 > 14)
                goto INSN_1810FD45F
            endif
		    System.Collections.Generic.List`1<Unity.Entities.ComponentSystemBase> m_Systems = world.m_Systems

		    System.Single alpha2 = m_Systems.alpha
		    alpha = alpha2

		    Unity.Core.TimeData time4 = .Time
		    System.Single deltaTime2 = time4.DeltaTime

		    System.Single single2 = Unity.Mathematics.math.min(1, deltaTime2) //(Single x, Single y)

		    INSN_1810FD45F:
		      = time4.

		    System.Single alpha3 = .alpha
		    alpha = alpha3

		    Unity.Core.TimeData time5 = .Time
		      = boolean6.
		    alpha3 = alpha

		    [instruction error - managed method being called is null]

		    if (time5 != 0)
                goto INSN_1810FD4BA
            endif
		    ulong local131 = 0

		    if (local131 > alpha)
                goto INSN_1810FD4BA
            endif
		    deltaTime2 = alpha

		    INSN_1810FD4BA:
		    ulong local132 = 0

		    boolean6.alpha = local132
		    ulong local134 = 0

		    .OnInputFocusLoss()

		    UnityEngine.GameObject gameObject4 = .gameObject
		    ulong local139 = 0

		    StunShared.UI.UIHelper.SetActive(gameObject4, local139) //(GameObject gameObject, Boolean isActive)

		    gameObject4.alpha = local134

		    INSN_1810FD511:
		      = gameObject4.

		    [instruction error - managed method being called is null]
		      = gameObject4.

		    if ( == 0)
                goto INSN_1810FD5B9
            endif
		    ulong local143 = 0
		    System.Int32 9 = 9

		    [instruction error - managed method being called is null]

		    if (gameObject4 == 0)
                goto INSN_1810FD5B9
            endif

		    System.Int32 int32 = .IndexOf(local143) //(T item)
		    int32 += 1

		    INSN_1810FD5B9:
		    ulong local145 = 0

		    Unity.Entities.EntityManager entityManager2 = .EntityManager
		      = local145.

		    ProjectM.Network.NetworkId componentData2 = .GetComponentData<ProjectM.Network.NetworkId>(local145) //(Entity entity)
		    enumeratorInstance.localUserNetworkId = componentData2
		    . = 0
		      = local145.
		    enumeratorInstance.colors = local145
		    ulong local148 = 0

		    ProjectM.ClientSettings clientSettings2 = ProjectM.SettingsManager.ClientSettings
		    ProjectM.InterfaceSettings interface2 = clientSettings2.Interface
		    System.Boolean showChatTimeStamps = interface2.ShowChatTimeStamps
		    enumeratorInstance.showTimeStamp = showChatTimeStamps
		    ulong local152 = 0

		    System.DateTime now = System.DateTime.Now

		    System.String string = .ToString("HH:mm") //(String format)
		    enumeratorInstance.timeStamp = string

		    [instruction error - managed method being called is null]
		    System.Int32 88 = 88

		    .ScheduleTimeInitialize()

		    .CompleteDependency()

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    .Execute()
		    ulong local163 = 0

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (time2 != 0)
                goto INSN_1810FDBEF
            endif

		    .WriteToDisplayClass(enumeratorInstance) //(<>c__DisplayClass24_0 displayClass)
		    System.Boolean local166 = "{il2cpp field on {'constant236' (constant value of type Cpp2IL.Core.Analysis.ResultModels.StackPointer)}, offset 0x5C}" == 1
		      = local87.

		    .StartUpdate()
		    ulong local167 = 0

		    ProjectM.ClientSettings clientSettings3 = ProjectM.SettingsManager.ClientSettings
		    ProjectM.InterfaceSettings interface3 = clientSettings3.Interface
		    System.Single chatSize = interface3.ChatSize
		    System.Int64 local171 = 32

		    while (local163 < interface3.SteamerMode)
		        ulong local172 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        System.String language = interface3.Language
		        System.Boolean steamerMode = interface3.SteamerMode

		        if (local172 != 0)

		            if (local172 != 0)

		                if (local172 != 0)

		                    if (local172 != 0)

		                        if (local172 == 1)
		                        else
		                        else
		                        else
		                        endif
                                
		                        System.Boolean local175 = steamerMode == True

		                        if (local175 == False)
                                    goto INSN_1810FD8C6
                                endif
		                    endif
                            
		                    ulong local176 = 0

		                    ProjectM.ClientSettings clientSettings4 = ProjectM.SettingsManager.ClientSettings
		                    ProjectM.InterfaceSettings interface4 = clientSettings4.Interface

		                    if (interface4.ShowGlobalChat != False)
                                goto INSN_1810FD857
                            endif

		                    if (interface3.SteamerMode == True)
                                goto INSN_1810FD8C6
                            endif

		                    INSN_1810FD857:
		                    ulong local179 = 0

		                    System.Boolean element = local176.GetElement(local3, local179) //(T& element, Int32 index)
		                      = element.
		                      = interface3.

		                    System.Boolean boolean7 = local3.Set()

		                    if (boolean7 == False)
                                goto INSN_1810FD8C6
                            endif
		                    ulong local184 = 0

		                    System.Single time6 = UnityEngine.Time.time
		                endif
                        
		                local163 += 1
		                local171 += 8
		            endwhile
                    

		            local163.EndUpdate()
		              = language.
		              = language.

		            local163.fontSize = chatSize

		            if (EndUpdate == 0)
                        goto INSN_1810FD99B
                    endif
		            ulong local188 = 0

		            if (EndUpdate == 0)
                        goto INSN_1810FD99B
                    endif

		            .fontSize = chatSize

		            INSN_1810FD99B:

		            .EndUpdate()

		            .EndUpdate()

		            [instruction error - managed method being called is null]
		            ulong local192 = 0

		            UnityEngine.UI.LayoutRebuilder.ForceRebuildLayoutImmediate()

		            Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdMapAsync = .GetNetworkIdMapAsync(local192) //(JobHandle& dependency)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClientChatSystem
	System.Void UpdateNewState(ProjectM.UI.ChatWindowState newState)
		System.Int32 local2 = newState.value__

		if (this != 0)

		    if (this != 0)

		        if (this == 1)

		            this.OnInputFocusLoss()
		            ProjectM.UI.HUDChatWindow _ChatWindow = this._ChatWindow

		            UnityEngine.GameObject gameObject = _ChatWindow.gameObject
		            ulong local8 = 0

		            StunShared.UI.UIHelper.SetActive(gameObject, local8) //(GameObject gameObject, Boolean isActive)
		            ProjectM.UI.HUDChatWindow _ChatWindow2 = this._ChatWindow
		        else
		            ProjectM.UI.HUDChatWindow _ChatWindow3 = this._ChatWindow

		            UnityEngine.GameObject gameObject2 = _ChatWindow3.gameObject
		            System.Int64 local15 = 1

		            StunShared.UI.UIHelper.SetActive(gameObject2, local15) //(GameObject gameObject, Boolean isActive)
		            ProjectM.UI.HUDChatWindow _ChatWindow4 = this._ChatWindow
		            TMPro.TMP_InputField chatInputField = _ChatWindow4.ChatInputField

		            UnityEngine.GameObject gameObject3 = chatInputField.gameObject
		            ulong local21 = 0

		            StunShared.UI.UIHelper.SetActive(gameObject3, local21) //(GameObject gameObject, Boolean isActive)
		        else
		            ProjectM.UI.HUDChatWindow _ChatWindow5 = this._ChatWindow

		            UnityEngine.GameObject gameObject4 = _ChatWindow5.gameObject
		            System.Int64 local26 = 1

		            StunShared.UI.UIHelper.SetActive(gameObject4, local26) //(GameObject gameObject, Boolean isActive)
		            ProjectM.UI.HUDChatWindow _ChatWindow6 = this._ChatWindow
		            TMPro.TMP_InputField chatInputField2 = _ChatWindow6.ChatInputField

		            UnityEngine.GameObject gameObject5 = chatInputField2.gameObject
		            System.Int64 local32 = 1

		            StunShared.UI.UIHelper.SetActive(gameObject5, local32) //(GameObject gameObject, Boolean isActive)
		            ProjectM.UI.HUDChatWindow _ChatWindow7 = this._ChatWindow

		            _ChatWindow7.FocusInputField()
		            ProjectM.InputSystem _InputSystem = this._InputSystem
		            ProjectM.UI.ClientChatSystem/ChatFocusedInputContext focusedInputContext = this.FocusedInputContext

		            Unity.Entities.World world = base.World
		            System.Int64 local39 = 600

		            _InputSystem.AddInputContext(focusedInputContext, world, local39) //(IInputContext inputContext, World contextOwner, Int32 order)

		            if (this._CurrentState != 2)
		                ProjectM.UI.HUDChatWindow _ChatWindow8 = this._ChatWindow
		                UnityEngine.CanvasGroup contentCanvasGroup = _ChatWindow8.ContentCanvasGroup
		            endif
                    
		            ulong local44 = 0

		            contentCanvasGroup.alpha = local44
		        endif
                

		        if (local2 == 0)
                    goto INSN_181100194
                endif
		        this._CurrentState = local2

		        INSN_181100194:
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClientChatSystem
	System.Void CreateSingleton()

		System.Boolean boolean = base.HasSingleton<ProjectM.UI.ChatInputFocused>()

		if (boolean == False)

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    Unity.Entities.Entity entity = .CreateEntity()

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    System.Boolean boolean2 = .AddComponent<ProjectM.UI.ChatInputFocused>(entity) //(Entity entity)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClientChatSystem
	System.Void RemoveSingleton()

		System.Boolean boolean = base.HasSingleton<ProjectM.UI.ChatInputFocused>()

		if (boolean != False)

		    Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    .DestroyEntity(singletonEntity) //(Entity entity)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClientChatSystem
	System.Boolean MessageTypeChatModeMatch(ProjectM.Network.ServerChatMessageType messageType, ProjectM.UI.ChatMode chatMode)

		if (chatMode != 0)

		    if (this != 0)

		        if (this != 0)

		            if (this != 0)

		                if (this != 1)
		                    ulong local3 = 0
		                    return local3
		                endif
                        
		                System.Boolean local4 = messageType == 7
		                return local4
		            endif
                    
		            System.Boolean local5 = messageType == 4
		            return local5
		        endif
                
		        System.Boolean local6 = messageType == 3
		        return local6
		    endif
            
		    System.Boolean local7 = messageType == 1
		    return local7
		endif
        
		System.Int64 local8 = 1
		return local8



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClientChatSystem
	System.Void _OnInputSubmit(System.String text)

		System.String string = text.Trim()

		if (string.m_stringLength > 0)

		    this.ParseCommand(string) //(String text)
		    ProjectM.UI.HUDChatWindow _ChatWindow = this._ChatWindow

		    _ChatWindow.ClearInputText()
		endif
        
		ProjectM.UI.HUDChatWindow _ChatWindow2 = this._ChatWindow
		UnityEngine.CanvasGroup contentCanvasGroup = _ChatWindow2.ContentCanvasGroup

		contentCanvasGroup.alpha = 1
		ulong local10 = 0

		System.Single time = UnityEngine.Time.time
		this._MessageTime = time
		System.Int32 2 = 2

		this.UpdateNewState(2) //(ChatWindowState newState)

		this.OnInputFocusLoss()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClientChatSystem
	System.Void _OnInputChanged(System.String text)
		System.Int32 2 = 2

		System.Boolean boolean = Project.Shared.ValidNameChecker.TryStripRegexPattern(text, "[
        	]+", 2) //(String& input, String regexPattern, RegexOptions options)

		if (boolean != False)
		    ProjectM.UI.HUDChatWindow _ChatWindow = this._ChatWindow
		    TMPro.TMP_InputField chatInputField = _ChatWindow.ChatInputField

		    chatInputField.SetTextWithoutNotify(text) //(String input)
		endif
        

		Unity.Entities.EntityManager entityManager = base.EntityManager
		ProjectM.UI.UIDataSystem _UIDataSystem = this._UIDataSystem

		ProjectM.Network.User componentData = .GetComponentData<ProjectM.Network.User>()
		  = componentData.

		System.Boolean boolean2 = text.EndsWith(" ") //(String value)

		if (boolean2 == False)
            goto INSN_18110060B
        endif
		System.Char[] local15 = new System.Char[1]
		local15[0] = 32

		System.String[] stringArray = text.Split(local15, 1, 1) //(Char[] separator, Int32 count, StringSplitOptions options)
		System.String local18 = stringArray[0]
		System.Int32 m_stringLength = local18.m_stringLength
		ulong local21 = 0

		System.String string = local18.Substring(local21, m_stringLength) //(Int32 startIndex, Int32 length)

		System.Boolean boolean3 = .HasSingleton()

		if (boolean3 == False)
            goto INSN_181100487
        endif

		T singleton = .GetSingleton()

		INSN_181100487:

		System.Boolean boolean4 = string.StartsWith("/") //(String value)

		if (boolean4 == False)
            goto INSN_18110060B
        endif

		if (string.m_stringLength <= 1)
            goto INSN_18110060B
        endif
		System.Int32 1 = 1

		System.String string2 = string.Substring(1) //(Int32 startIndex)

		if ( == 0)
            goto INSN_181100510
        endif

		System.Boolean boolean5 = System.String.Equals(string2, "g") //(String a, String b)

		if (boolean5 != False)
            goto INSN_181100504
        endif

		System.Boolean boolean6 = System.String.Equals(string2, "global") //(String a, String b)

		if (boolean6 == False)
            goto INSN_181100510
        endif

		INSN_181100504:
		this._DefaultMode = 0

		INSN_181100510:

		System.Boolean boolean7 = System.String.Equals(string2, "t") //(String a, String b)

		if (boolean7 != False)
            goto INSN_181100625
        endif

		System.Boolean boolean8 = System.String.Equals(string2, "team") //(String a, String b)

		if (boolean8 != False)
            goto INSN_181100625
        endif

		System.Boolean boolean9 = System.String.Equals(string2, "a") //(String a, String b)

		if (boolean9 != False)
            goto INSN_181100625
        endif

		System.Boolean boolean10 = System.String.Equals(string2, "allies") //(String a, String b)

		if (boolean10 != False)
            goto INSN_181100625
        endif

		System.Boolean boolean11 = System.String.Equals(string2, "c") //(String a, String b)

		if (boolean11 != False)
            goto INSN_181100625
        endif

		System.Boolean boolean12 = System.String.Equals(string2, "clan") //(String a, String b)

		if (boolean12 != False)
            goto INSN_181100625
        endif

		System.Boolean boolean13 = System.String.Equals(string2, "l") //(String a, String b)

		if (boolean13 != False)
            goto INSN_18110061C
        endif

		System.Boolean boolean14 = System.String.Equals(string2, "local") //(String a, String b)

		if (boolean14 != False)
            goto INSN_18110061C
        endif

		System.Boolean boolean15 = System.String.Equals(string2, "system") //(String a, String b)

		if (boolean15 == False)
            goto INSN_18110060B
        endif

		if ( == 0)
            goto INSN_18110060B
        endif
		this._DefaultMode = 5
		ProjectM.UI.HUDChatWindow _ChatWindow2 = this._ChatWindow

		_ChatWindow2.ClearInputText()

		INSN_18110060B:
		return

		INSN_18110061C:
		this._DefaultMode = 4

		INSN_181100625:

		System.Boolean isInTeam = this.IsInTeam()

		if (isInTeam != False)
            goto INSN_181100674
        endif

		Unity.Entities.EntityManager entityManager2 = base.EntityManager
		ProjectM.UI.HUDChatWindow _ChatWindow3 = this._ChatWindow
		StunLocalization.LocalizationKey youAreNotInAClan = _ChatWindow3.YouAreNotInAClan

		System.String string3 = StunLocalization.Localization.Get(youAreNotInAClan, True) //(LocalizationKey key, Boolean logIfNotExists)

		ProjectM.ClientSystemChatUtils.AddLocalSystemMessage(entityManager2, string3) //(EntityManager entityManager, String message)

		INSN_181100674:
		this._DefaultMode = 2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClientChatSystem
	System.Void ParseCommand(System.String text)
		ulong local3 = 0
		ulong local4 = 0
		ulong local5 = 0
		System.Int64 local6 = 256
		ulong local7 = 0
		System.Int32 1 = 1
		System.Char[] local8 = new System.Char[0]
		System.Int64 local9 = 32
		local8[0] = local9
		System.Int64 local10 = 2

		System.String[] local11 = text.Split()
		System.Int32 local12 = local11.Length
		System.String local13 = local11[0]

		if (local12 > 1)
		    System.String local14 = local11[1]
		else
		endif
        
		ulong local15 = 0

		System.Boolean local16 = local13.StartsWith("/") //(String value)

		if (local16 != False)
            goto INSN_1810FE246
        endif

		if (text.m_stringLength <= 124)
            goto INSN_1810FE083
        endif
		ulong local17 = 0
		ulong local18 = 0
		System.Int32 124 = 124

		System.String local19 = text.Substring(local18, 124) //(Int32 startIndex, Int32 length)

		INSN_1810FE083:
		ulong local20 = 0

		Unity.Entities.EntityManager local21 = base.EntityManager
		ProjectM.UI.UIDataSystem local22 = this._UIDataSystem
		ProjectM.UI.UIDataSystem/LocalUserData local23 = local22.LocalUser

		ProjectM.Network.NetworkId local24 = .GetComponentData<ProjectM.Network.NetworkId>()
		ProjectM.Network.ChatMessageType local25 = this._DefaultMode

		if (local25 > 5)
            goto INSN_1810FECC4
        endif
		 += constant57
		ulong local26 = 0

		Unity.Entities.EntityManager local27 = base.EntityManager
		ulong local28 = 0

		this.SendChatMessageOfType(local27, local19, local28, local3) //(EntityManager entityManager, String text, ChatMessageType chatMessageType, NetworkId networkId)
		ulong local29 = 0

		Unity.Entities.EntityManager local30 = base.EntityManager
		System.Int64 local31 = 1
		ulong local32 = 0

		Unity.Entities.EntityManager local33 = base.EntityManager

		this.SendChatMessageOfType()
		ulong local34 = 0

		Unity.Entities.EntityManager local35 = base.EntityManager
		System.Int64 local36 = 3
		ulong local37 = 0

		Unity.Entities.EntityManager local38 = base.EntityManager
		ProjectM.Network.NetworkId local39 = this._WhisperUser
		System.Int64 local40 = 3

		this.SendChatMessageOfType()
		ulong local41 = 0

		Unity.Entities.EntityManager local42 = base.EntityManager
		ProjectM.Network.NetworkId local43 = this._WhisperUser
		System.Int64 local44 = 4

		ProjectM.ClientSystemChatUtils.AddLocalMessage()
		return
		ulong local45 = 0

		Unity.Entities.EntityManager local46 = base.EntityManager
		System.Int64 local47 = 4

		this.SendChatMessageOfType()
		ulong local48 = 0

		Unity.Entities.EntityManager local49 = base.EntityManager
		System.Int64 local50 = 7
		ulong local51 = 0

		Unity.Entities.EntityManager local52 = base.EntityManager
		System.Int64 local53 = 5

		this.SendChatMessageOfType()

		INSN_1810FE246:
		ulong local54 = 0

		UnityEngine.Debug.Log("Command missing!") //(Object message)
		ulong local55 = 0
		System.Int32 1 = 1

		System.String local56 = local13.Substring(1) //(Int32 startIndex)
		ulong local57 = 0

		[instruction error - managed method being called is null]

		if (local56 != 0)
            goto INSN_1810FEA06
        endif
		ulong local58 = 0

		[instruction error - managed method being called is null]

		if (local56 != 0)
            goto INSN_1810FEA06
        endif
		ulong local59 = 0

		[instruction error - managed method being called is null]

		if (local56 != 0)
            goto INSN_1810FE972
        endif
		ulong local60 = 0

		[instruction error - managed method being called is null]

		if (local56 != 0)
            goto INSN_1810FE847
        endif
		ulong local61 = 0

		[instruction error - managed method being called is null]

		if (local56 != 0)
            goto INSN_1810FE847
        endif
		ulong local62 = 0

		[instruction error - managed method being called is null]

		if (local56 != 0)
            goto INSN_1810FE35C
        endif
		ulong local63 = 0

		[instruction error - managed method being called is null]

		if (local56 != 0)
            goto INSN_1810FE35C
        endif
		ulong local64 = 0

		[instruction error - managed method being called is null]

		if (local56 == 0)
            goto INSN_1810FE648
        endif

		INSN_1810FE35C:
		System.Int64 local65 = 4
		System.UInt32 local66 = local65 - 1

		..ctor()
		ulong local67 = 0

		ProjectM.TeamChecker local68 = ProjectM.TeamChecker.Create()
		System.Int32 local69 = local68._GetUnitTeam.m_TypeIndex



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClientChatSystem
	static System.String LimitString(System.String text, System.Int32 length)

		if (text.m_stringLength > length)
		    ulong local3 = 0

		    System.String string = text.Substring(local3, length) //(Int32 startIndex, Int32 length)
		endif
        
		return text
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClientChatSystem
	System.Boolean TryGetUserNetworkIdByCharacterName(System.String userName, ProjectM.Network.NetworkId& networkId)
		. = 18446744073709551614
		System.Int32 112 = 112
		ulong local5 = 0

		..ctor(userName) //(String source)
		ulong local7 = 0

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		System.Int32 112 = 112

		.ScheduleTimeInitialize(this, local5) //(ClientChatSystem componentSystem, <>c__DisplayClass33_0& displayClass)

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>TryGetUserNetworkIdByCharacterName_LambdaJob0_entityQuery = this.<>TryGetUserNetworkIdByCharacterName_LambdaJob0_entityQuery
		ulong local14 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_TryGetUserNetworkIdByCharacterName_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>TryGetUserNetworkIdByCharacterName_LambdaJob0_profilerMarker = this.<>TryGetUserNetworkIdByCharacterName_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_TryGetUserNetworkIdByCharacterName_LambdaJob0>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant21 != 0)
            goto INSN_1810FF73B
        endif

		.WriteToDisplayClass(local5) //(<>c__DisplayClass33_0& displayClass)

		[instruction error - managed method being called is null]
		return <>c__DisplayClass_TryGetUserNetworkIdByCharacterName_LambdaJob0

		INSN_1810FF73B:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClientChatSystem
	System.Boolean TryGetCharacter(ProjectM.Network.NetworkId networkId, Unity.Entities.Entity& characterEntity)
		ulong local3 = 0
		ulong local4 = 0

		[instruction error - managed method being called is null]
		characterEntity.Index = local3
		ProjectM.Network.NetworkIdSystem _NetworkIdSystem = this._NetworkIdSystem
		ulong local6 = 0

		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdMapAsync = .GetNetworkIdMapAsync()

		.Complete()

		System.Boolean boolean = .TryGetValue(networkId, local6) //(TKey key, TValue& item)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.Controller>(entityManager, local6, local3) //(EntityManager entityManager, Entity entity, T& component)

		    if (boolean2 != False)

		        Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()
		        characterEntity.Index = syncedEntityOrNull
		        return True
		    endif
            
		    ulong local17 = 0
		    return local17
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClientChatSystem
	System.Boolean TryGetUserCharacterName(ProjectM.Network.NetworkId networkId, System.String& userName)
		System.Collections.Generic.Dictionary`2<ProjectM.Network.NetworkId,System.String> _CachedUserNames = this._CachedUserNames

		System.Boolean boolean = _CachedUserNames.TryGetValue()

		if (boolean == False)
		    ProjectM.Network.NetworkIdSystem _NetworkIdSystem = this._NetworkIdSystem
		    ulong local8 = 0

		    Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdMapAsync = .GetNetworkIdMapAsync()

		    .Complete()

		    System.Boolean boolean2 = .TryGetValue(networkId, local8) //(TKey key, TValue& item)

		    if (boolean2 == False)
                goto INSN_1810FF414
            endif

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.Network.UserClient>()

		    if (boolean3 == False)
                goto INSN_1810FF414
            endif

		    System.String string = .ToString()
		    userName. = string
		    System.Collections.Generic.Dictionary`2<ProjectM.Network.NetworkId,System.String> _CachedUserNames2 = this._CachedUserNames
		    throw new System.NullReferenceException()
		endif
        
		return True

		INSN_1810FF414:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClientChatSystem
	System.Boolean TryGetClientUser(ProjectM.Network.NetworkId networkId, ProjectM.Network.UserClient& user)
		ProjectM.Network.NetworkIdSystem _NetworkIdSystem = this._NetworkIdSystem
		ulong local5 = 0

		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdMapAsync = .GetNetworkIdMapAsync()

		.Complete()

		System.Boolean boolean = .TryGetValue(networkId, local5) //(TKey key, TValue& item)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.Network.UserClient>()

		    if (boolean2 != False)
		        return True
		    endif
            
		    ulong local14 = 0
		    return local14
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClientChatSystem
	System.Boolean TryGetUser(ProjectM.Network.NetworkId networkId, ProjectM.Network.User& user)
		ProjectM.Network.NetworkIdSystem _NetworkIdSystem = this._NetworkIdSystem
		ulong local5 = 0

		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdMapAsync = .GetNetworkIdMapAsync()

		.Complete()

		System.Boolean boolean = .TryGetValue(networkId, local5) //(TKey key, TValue& item)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.Network.User>()

		    if (boolean2 != False)
		        return True
		    endif
            
		    ulong local14 = 0
		    return local14
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClientChatSystem
	System.Boolean TryGetUserEntity(ProjectM.Network.NetworkId networkId, Unity.Entities.Entity& userEntity)
		ulong local3 = 0
		userEntity.Index = local3
		ProjectM.Network.NetworkIdSystem _NetworkIdSystem = this._NetworkIdSystem

		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdMapAsync = .GetNetworkIdMapAsync()

		.Complete()

		System.Boolean boolean = .TryGetValue()
		System.Boolean local10 = boolean != False
		return local10
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClientChatSystem
	System.Void SendChatMessageOfType(Unity.Entities.EntityManager entityManager, System.String text, ProjectM.Network.ChatMessageType chatMessageType, ProjectM.Network.NetworkId networkId)
		System.Int32 local5 = chatMessageType.value__

		Unity.Collections.FixedString512 fixedString512 = Unity.Collections.FixedString512.op_Implicit()
		  = fixedString512.

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.ChatMessageEvent>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClientChatSystem
	System.Void _OnInputSelect(System.String arg0)
		ProjectM.InputSystem _InputSystem = this._InputSystem
		ProjectM.UI.ClientChatSystem/ChatFocusedInputContext focusedInputContext = this.FocusedInputContext

		Unity.Entities.World world = base.World

		_InputSystem.AddInputContext(focusedInputContext, world, 99) //(IInputContext inputContext, World contextOwner, Int32 order)

		System.Boolean boolean = base.HasSingleton<ProjectM.UI.ChatInputFocused>()

		if (boolean == False)

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    Unity.Entities.Entity entity = .CreateEntity()

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    System.Boolean boolean2 = .AddComponent<ProjectM.UI.ChatInputFocused>(entity) //(Entity entity)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClientChatSystem
	System.Void _OnInputDeselect(System.String arg0)

		this.OnInputFocusLoss()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClientChatSystem
	System.Void _OnInputEndEdit(System.String arg0)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClientChatSystem
	System.Void OnInputFocusLoss()
		ProjectM.UI.HUDChatWindow _ChatWindow = this._ChatWindow
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_ChatWindow, local3) //(Object x, Object y)

		if (boolean == False)
		    ulong local5 = 0

		    System.Single time = UnityEngine.Time.time
		    ProjectM.InputSystem _InputSystem = this._InputSystem
		    this._MessageTime = time
		    ProjectM.UI.ClientChatSystem/ChatFocusedInputContext focusedInputContext = this.FocusedInputContext

		    _InputSystem.RemoveInputContext(focusedInputContext) //(IInputContext inputContext)
		    System.Int32 2 = 2

		    this.UpdateNewState(2) //(ChatWindowState newState)

		    System.Boolean boolean2 = base.HasSingleton<ProjectM.UI.ChatInputFocused>()

		    if (boolean2 != False)

		        Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		        Unity.Entities.EntityManager entityManager = base.EntityManager

		        .DestroyEntity(singletonEntity) //(Entity entity)
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClientChatSystem
	System.Void .ctor()
		System.Collections.Generic.List`1<ProjectM.Network.ChatMessageType> list = new System.Collections.Generic.List`1<ProjectM.Network.ChatMessageType>()

		list..ctor()
		this._MessageTypeContexts = list
		System.Collections.Generic.Dictionary`2<ProjectM.Network.NetworkId,System.String> dictionary = new System.Collections.Generic.Dictionary`2<ProjectM.Network.NetworkId,System.String>()

		dictionary..ctor()
		this._CachedUserNames = dictionary

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClientChatSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 2
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Network.UserClient>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local7[1] = componentType2
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>UpdateFilteredNames_entityQuery = constant40
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local13 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local13, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_UpdateFilteredNames.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local14 = 0
		ulong local15 = 0
		ulong local16 = 0
		System.Int32 constant46 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("UpdateFilteredNames", {'constant46' (constant value of type System.UInt16)}, local14, local16) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>UpdateFilteredNames_profilerMarker = intPtr
		System.Int64 local18 = 1
		Unity.Entities.EntityQueryDesc[] local19 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local19[0] = entityQueryDesc2
		System.Int64 local22 = 1
		Unity.Entities.ComponentType[] local23 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.UI.ToggleChatEvent>()
		local23[0] = componentType3
		entityQueryDesc2.All = local23

		[instruction error - managed method being called is null]
		ulong local26 = 0
		ulong local27 = 0
		System.Int32 constant63 = 1
		this.<>OnUpdate_LambdaJob1_entityQuery = constant62

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob1", {'constant63' (constant value of type System.UInt16)}, local26, local27) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob1_profilerMarker = intPtr2
		System.Int64 local29 = 1
		Unity.Entities.EntityQueryDesc[] local30 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc3 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc3..ctor()
		local30[0] = entityQueryDesc3
		System.Int64 local33 = 2
		Unity.Entities.ComponentType[] local34 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.ReceiveNetworkEventTag>()
		local34[0] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.ChatMessageServerEvent>()
		local34[1] = componentType5
		entityQueryDesc3.All = local34

		[instruction error - managed method being called is null]
		ulong local38 = 0
		ulong local39 = 0
		System.Int32 constant84 = 1
		this.<>OnUpdate_LambdaJob2_entityQuery = constant83

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob2", {'constant84' (constant value of type System.UInt16)}, local38, local39) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob2_profilerMarker = intPtr3
		System.Int64 local41 = 1
		Unity.Entities.EntityQueryDesc[] local42 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc4 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc4..ctor()
		local42[0] = entityQueryDesc4
		System.Int64 local45 = 2
		Unity.Entities.ComponentType[] local46 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalControlled>()
		local46[0] = componentType6

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Team>()
		local46[1] = componentType7
		entityQueryDesc4.All = local46

		[instruction error - managed method being called is null]
		this.<>ParseCommand_LambdaJob0_entityQuery = constant104
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local52 = 0

		jobChunkRunWithoutJobSystemDelegate2..ctor(local52, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_ParseCommand_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_ParseCommand_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_ParseCommand_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		ulong local56 = 0
		ulong local57 = 0
		System.Int32 constant114 = 1

		System.IntPtr intPtr4 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("ParseCommand_LambdaJob0", {'constant114' (constant value of type System.UInt16)}, local56, local57) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>ParseCommand_LambdaJob0_profilerMarker = intPtr4
		System.Int64 local59 = 1
		Unity.Entities.EntityQueryDesc[] local60 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc5 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc5..ctor()
		local60[0] = entityQueryDesc5
		System.Int64 local63 = 2
		Unity.Entities.ComponentType[] local64 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local64[0] = componentType8

		Unity.Entities.ComponentType componentType9 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.NetworkId>()
		local64[1] = componentType9
		entityQueryDesc5.All = local64

		[instruction error - managed method being called is null]
		this.<>TryGetUserNetworkIdByCharacterName_LambdaJob0_entityQuery = constant133
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local70 = 0

		jobChunkRunWithoutJobSystemDelegate4..ctor(local70, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_TryGetUserNetworkIdByCharacterName_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_TryGetUserNetworkIdByCharacterName_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate5 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_TryGetUserNetworkIdByCharacterName_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate5
		ulong local74 = 0
		ulong local75 = 0
		System.Int32 constant143 = 1

		System.IntPtr intPtr5 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("TryGetUserNetworkIdByCharacterName_LambdaJob0", {'constant143' (constant value of type System.UInt16)}, local74, local75) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>TryGetUserNetworkIdByCharacterName_LambdaJob0_profilerMarker = intPtr5
		System.Int64 local77 = 1
		Unity.Entities.ComponentType[] local78 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType10 = Unity.Entities.ComponentType.ReadOnly<ProjectM.UI.ChatInputFocused>()
		local78[0] = componentType10

		[instruction error - managed method being called is null]
		System.Int64 local81 = 1
		this._SingletonEntityQuery_ChatInputFocused_5 = constant148
		Unity.Entities.ComponentType[] local82 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType11 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalUser>()
		local82[0] = componentType11

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_LocalUser_6 = constant156
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClientChatSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForUpdateFilteredNames_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Network.UserClient>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClientChatSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob1_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.UI.ToggleChatEvent>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClientChatSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob2_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.ReceiveNetworkEventTag>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.ChatMessageServerEvent>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClientChatSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForParseCommand_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalControlled>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Team>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClientChatSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForTryGetUserNetworkIdByCharacterName_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.NetworkId>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClientChatSystem
	static System.Void Initialize$<>c__DisplayClass_ParseCommand_LambdaJob0_RunWithoutJobSystem_0000045F$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClientChatSystem
	static System.Void Initialize$<>c__DisplayClass_TryGetUserNetworkIdByCharacterName_LambdaJob0_RunWithoutJobSystem_00000468$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


