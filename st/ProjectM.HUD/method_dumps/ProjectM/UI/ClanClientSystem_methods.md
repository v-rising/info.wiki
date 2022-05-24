Type: ClanClientSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanClientSystem
	System.Void OnCreate()
		ulong local1 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		this._InputSystem = inputSystem

		Unity.Entities.World world = base.World

		ProjectM.UI.UIDataSystem existingSystem = world.GetExistingSystem<ProjectM.UI.UIDataSystem>()
		this._UIDataSystem = existingSystem
		ulong local6 = 0
		System.Int32 4 = 4

		..ctor(4) //(Allocator allocator)
		this._TempClanPlayerInvites = local6

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._ServerGameBalanceSettings = constant15
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanClientSystem
	System.Void OnDestroy()

		.Dispose()
		ProjectM.UI.ClanParent _ClanParent = this._ClanParent
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_ClanParent, local3) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.ClanParent _ClanParent2 = this._ClanParent

		    UnityEngine.GameObject gameObject = _ClanParent2.gameObject

		    UnityEngine.Object.Destroy(gameObject) //(Object obj)
		endif
        
		ProjectM.InputSystem _InputSystem = this._InputSystem

		_InputSystem.RemoveInputContext(this) //(IInputContext inputContext)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanClientSystem
	System.Void OnStartRunning()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		Unity.Entities.World world = base.World

		_InputSystem.AddInputContext(this, world, 501) //(IInputContext inputContext, World contextOwner, Int32 order)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanClientSystem
	System.Void GetConsumedInputs(ProjectM.ControllerType controllerType, ProjectM.InputFlag& keyFlags, ProjectM.AnalogInput& analogFlags)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanClientSystem
	System.Void HandleInput(ProjectM.InputState inputState)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanClientSystem
	System.Void OnUpdate()
		ulong local3 = 0
		ulong local6 = 0
		ulong local7 = 0
		ProjectM.UI.UIDataSystem _UIDataSystem = this._UIDataSystem
		ProjectM.UI.UIDataSystem/UIComponents uIComponents = _UIDataSystem.UI

		System.Boolean boolean = UnityEngine.Object.op_Equality()

		if (boolean == False)
		    ProjectM.UI.ClanParent _ClanParent = this._ClanParent
		    ulong local23 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(_ClanParent, local23) //(Object x, Object y)

		    if (boolean2 != False)

		        this.InitializeClanParentUI()
		    endif
            
		    System.Collections.Generic.List`1<ProjectM.UI.ClanPlayerEntry/Data> _ClanPlayers = this._ClanPlayers

		    _ClanPlayers.Clear()
		    System.Collections.Generic.List`1<ProjectM.UI.ClanInvitePlayerEntry/Data> _ClanPlayerInvites = this._ClanPlayerInvites

		    _ClanPlayerInvites.Clear()

		    .Clear()
		    ProjectM.UI.UIDataSystem _UIDataSystem2 = this._UIDataSystem
		    ProjectM.UI.UIDataSystem/LocalUserData localUser = _UIDataSystem2.LocalUser
		    Unity.Entities.Entity controlledEntity = _UIDataSystem2.LocalUser.ControlledEntity
		    Unity.Mathematics.float3 characterPosition = _UIDataSystem2.LocalUser.CharacterPosition
		      = _UIDataSystem2.
		    System.Single single = _UIDataSystem2.LocalUser.ControlledPosition.y
		      = _UIDataSystem2.
		      = _UIDataSystem2.
		      = _UIDataSystem2.
		    ulong local33 = 0
		    System.Int32 3 = 3

		    ..ctor(3) //(Allocator allocator)

		    ..ctor()
		    ulong local36 = 0

		    [instruction error - managed method being called is null]

		    ProjectM.TeamCheckerMain teamCheckerMain = ProjectM.TeamCheckerMain.Create()
		    Unity.Collections.NativeList`1<Unity.Entities.Entity> _TeamsChecked = teamCheckerMain._TeamsChecked

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		    .ScheduleTimeInitialize()

		    base.CompleteDependency()
		    ulong local47 = 0

		    System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		    if (jobCompilerEnabled == False)
                goto INSN_1810F5956
            endif
		     += 8

		    INSN_1810F5956:
		    Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.ClanClientSystem/ProjectM.UI.<>c__DisplayClass_FindClanMembers.s_RunWithoutJobSystemDelegateFieldNoBurst
		    Unity.Profiling.ProfilerMarker <>FindClanMembers_profilerMarker = this.<>FindClanMembers_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunIJob<ProjectM.UI.ClanClientSystem/ProjectM.UI.<>c__DisplayClass_FindClanMembers>()
		    System.Int64 local53 = 1
		    ulong local54 = 0
		    System.Int32 20 = 20

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (local7 != 0)
                goto INSN_1810F6088
            endif

		    if (local53 == 0)
                goto INSN_1810F59E0
            endif
		    System.UInt32 local56 = local53 - 1

		    INSN_1810F59E0:

		    .WriteToDisplayClass()

		    System.Int32 length = .Length

		    if (length <= 0)
                goto INSN_1810F5CDB
            endif

		    Unity.Entities.Entity item = .Item

		    Unity.Entities.EntityManager entityManager = .EntityManager

		    ProjectM.Network.User componentData = .GetComponentData<ProjectM.Network.User>()

		    Unity.Entities.EntityManager entityManager2 = .EntityManager

		    ProjectM.Network.UserClient componentData2 = .GetComponentData<ProjectM.Network.UserClient>()
		      = componentData2.
		      = componentData2.
		      = componentData2.
		    Unity.Collections.FixedString64 filteredCharacterName = componentData2.FilteredCharacterName
		      = componentData2.
		    System.Byte byte0014 = componentData2.FilteredCharacterName.bytes.offset0016.byte0014
		    System.Byte byte00142 = componentData2.FilteredCharacterName.bytes.offset0032.byte0014

		    Unity.Entities.EntityManager entityManager3 = .EntityManager

		    System.Boolean boolean3 = .HasComponent<ProjectM.Network.LocalUser>(item) //(Entity entity)

		    if (boolean3 != False)
                goto INSN_1810F5CB3
            endif
		    ulong local74 = 0

		    System.String string = .ToString()

		    if (string.m_stringLength <= 0)
                goto INSN_1810F5C02
            endif
		    ulong local78 = 0
		    System.Int32 1 = 1

		    System.String string2 = string.Substring(local78, 1) //(Int32 startIndex, Int32 length)

		    System.String string3 = string2.ToUpper()
		    System.Int32 1 = 1

		    System.String string4 = string.Substring(1) //(Int32 startIndex)

		    System.String string5 = string4.ToLower()

		    System.String string6 = System.String.Concat(string3, string5) //(String str0, String str1)

		    INSN_1810F5C02:
		    ulong local88 = 0

		    Unity.Entities.EntityManager entityManager4 = .EntityManager

		    System.Boolean boolean4 = EntityManagerExtensions.TryGetComponentData<ProjectM.UserHealth>(entityManager4, item, local6) //(EntityManager entityManager, Entity entity, T& component)

		    if (boolean4 == False)
                goto INSN_1810F5C6B
            endif

		    INSN_1810F5C6B:

		    entityManager4.Add()

		    INSN_1810F5CB3:
		    local54 += 1

		    System.Int32 length2 = .Length

		    INSN_1810F5CDB:

		    [instruction error - managed method being called is null]

		    .ScheduleTimeInitialize()

		    .CompleteDependency()
		    ulong local102 = 0

		    System.Boolean jobCompilerEnabled2 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		    if (jobCompilerEnabled2 == False)
                goto INSN_1810F5D6A
            endif
		     += 8

		    INSN_1810F5D6A:
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.UI.ClanClientSystem/ProjectM.UI.<>c__DisplayClass_FindClanInvites.s_RunWithoutJobSystemDelegateFieldNoBurst

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.ClanClientSystem/ProjectM.UI.<>c__DisplayClass_FindClanInvites>()
		    ulong local107 = 0
		    System.Int32 20 = 20

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (local7 != 0)
                goto INSN_1810F6093
            endif

		    .WriteToDisplayClass()

		    System.Int32 length3 = local54.Length

		    if (length3 <= 0)
                goto INSN_1810F5EA6
            endif

		    T item2 = .Item
		      = .
		      = .
		      = .

		    local7.Add()
		    local107 += 1

		    System.Int32 length4 = local7.Length

		    INSN_1810F5EA6:

		    System.Boolean boolean5 = local7.HasSingleton()

		    if (boolean5 == False)
                goto INSN_1810F5EF1
            endif

		    ProjectM.ServerGameBalanceSettings singleton = .GetSingleton()

		    INSN_1810F5EF1:
		    System.Byte byte0002 = singleton.UnlockedResearch.buffer.offset0016.byte0002

		    System.Int32 length5 = .Length
		    byte0002 += length5

		    if (byte0002 >= constant140)
                goto INSN_1810F5FE8
            endif
		    ulong local120 = 0

		    .Add(local120) //(T item)
		    byte0002 += 1

		    INSN_1810F5FE8:
		      = local120.

		    .UpdateEntry()

		    .Refresh()

		    .Dispose()

		    .Dispose()
		endif
        
		return
		throw new System.NullReferenceException()

		INSN_1810F6088:

		INSN_1810F6093:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanClientSystem
	System.Void InitializeClanParentUI()
		ProjectM.UI.UIDataSystem _UIDataSystem = this._UIDataSystem
		ProjectM.UI.UIDataSystem/UIComponents uIComponents = _UIDataSystem.UI
		  = uIComponents.
		  = uIComponents.

		ProjectM.UI.ClanParent clanParent = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.ClanParent>()
		this._ClanParent = clanParent
		ProjectM.UI.ClanParent _ClanParent = this._ClanParent
		ProjectM.UI.ClanPlayerEntry clanPlayerEntryPrefab = _ClanParent.ClanPlayerEntryPrefab
		UnityEngine.UI.GridLayoutGroup clanPlayerParent = _ClanParent.ClanPlayerParent
		System.Action`2<ProjectM.UI.ClanPlayerEntry,ProjectM.UI.ClanPlayerEntry/Data> action = new System.Action`2<ProjectM.UI.ClanPlayerEntry,ProjectM.UI.ClanPlayerEntry/Data>()

		action..ctor(this, {'<InitializeClanParentUI>b__13_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.ClanPlayerEntry,ProjectM.UI.ClanPlayerEntry/Data> gridSelectionGroup = new ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.ClanPlayerEntry,ProjectM.UI.ClanPlayerEntry/Data>()
		ulong local10 = 0

		gridSelectionGroup..ctor(clanPlayerEntryPrefab, clanPlayerParent, action, local10, local10, local10) //(T prefab, LayoutGroup parent, Action`2 onEntryUpdate, Boolean canSelectEntries, Action`1 onEntryInitialized, List`1 preInstantiatedEntries)
		_ClanParent.ClanPlayerEntries = gridSelectionGroup
		ProjectM.UI.ClanParent _ClanParent2 = this._ClanParent
		ProjectM.UI.ClanInvitedEntry clanInvitedEntry = _ClanParent2.ClanInvitedEntry
		ProjectM.UI.SimpleStunButton accept = clanInvitedEntry.Accept
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick = accept.m_OnClick
		UnityEngine.Events.UnityAction unityAction = new UnityEngine.Events.UnityAction()

		unityAction..ctor(this, {'<InitializeClanParentUI>b__13_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick.AddListener(unityAction) //(UnityAction call)
		ProjectM.UI.ClanParent _ClanParent3 = this._ClanParent
		ProjectM.UI.ClanInvitedEntry clanInvitedEntry2 = _ClanParent3.ClanInvitedEntry
		ProjectM.UI.SimpleStunButton decline = clanInvitedEntry2.Decline
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick2 = decline.m_OnClick
		UnityEngine.Events.UnityAction unityAction2 = new UnityEngine.Events.UnityAction()

		unityAction2..ctor(this, {'<InitializeClanParentUI>b__13_2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick2.AddListener(unityAction2) //(UnityAction call)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanClientSystem
	System.Void .ctor()
		System.Collections.Generic.List`1<ProjectM.UI.ClanPlayerEntry/Data> list = new System.Collections.Generic.List`1<ProjectM.UI.ClanPlayerEntry/Data>()

		list..ctor()
		this._ClanPlayers = list
		System.Collections.Generic.List`1<ProjectM.UI.ClanInvitePlayerEntry/Data> list2 = new System.Collections.Generic.List`1<ProjectM.UI.ClanInvitePlayerEntry/Data>()

		list2..ctor()
		this._ClanPlayerInvites = list2

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanClientSystem
	System.Void <InitializeClanParentUI>b__13_0(ProjectM.UI.ClanPlayerEntry entry, ProjectM.UI.ClanPlayerEntry/Data data)
		ulong local3 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		LocalizedText name = entry.Name

		name.ForceSet()
		ProjectM.UI.CharacterHUDSettings characterHUDSettings = entry.CharacterHUDSettings
		System.Collections.Generic.List`1<ProjectM.UI.CharacterHUDSettings/TeamHUDSetting> teamHUDSettings = characterHUDSettings.TeamHUDSettings

		if ( <= 0)
		    ulong local9 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		endif
        
		T[] _items = teamHUDSettings._items
		UnityEngine.UI.Image healthImage = entry.HealthImage
		T local13 = _items[2]
		T local14 = _items[0]
		T local15 = _items[6]
		T local16 = _items[4]
		System.Single healthFill = data.HealthFill

		StunShared.UI.UIHelper.SetFillAmount(healthImage, healthFill) //(Image image, Single fillAmount)
		System.Single recoveryFill = data.RecoveryFill
		UnityEngine.UI.Image recoveryImage = entry.RecoveryImage

		StunShared.UI.UIHelper.SetFillAmount(recoveryImage, recoveryFill) //(Image image, Single fillAmount)
		System.Single recentDamageTakenFill = data.RecentDamageTakenFill
		UnityEngine.UI.Image healthRecentDamageTakenImage = entry.HealthRecentDamageTakenImage

		StunShared.UI.UIHelper.SetFillAmount(healthRecentDamageTakenImage, recentDamageTakenFill) //(Image image, Single fillAmount)
		UnityEngine.UI.Image healthImage2 = entry.HealthImage

		UnityEngine.Color32 color32 = UnityEngine.Color32.op_Implicit()
		System.Int32 local28 = color32.rgba

		StunShared.UI.UIHelper.SetColor()
		UnityEngine.UI.Image healthFrameImage = entry.HealthFrameImage

		UnityEngine.Color32 color322 = UnityEngine.Color32.op_Implicit()
		System.Int32 local33 = color322.rgba

		StunShared.UI.UIHelper.SetColor()
		UnityEngine.UI.Image healthRecentDamageTakenImage2 = entry.HealthRecentDamageTakenImage

		UnityEngine.Color32 color323 = UnityEngine.Color32.op_Implicit()
		System.Int32 local38 = color323.rgba

		StunShared.UI.UIHelper.SetColor()
		System.Single maxHealth = data.MaxHealth
		System.Collections.Generic.List`1<UnityEngine.GameObject> _HealthChunks = entry._HealthChunks

		entry.SetupChunks(_HealthChunks, maxHealth, 20) //(List`1 chunkList, Single maxValue, Single valuePerChunk)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanClientSystem
	System.Void <InitializeClanParentUI>b__13_1()
		ProjectM.UI.ClanParent _ClanParent = this._ClanParent
		ProjectM.UI.ClanInvitedEntry clanInvitedEntry = _ClanParent.ClanInvitedEntry
		Unity.Entities.Entity clanEntity = clanInvitedEntry.ClanEntity

		System.Boolean boolean = base.HasComponent<ProjectM.Network.NetworkId>(clanEntity) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager = base.EntityManager
		    ProjectM.UI.ClanParent _ClanParent2 = this._ClanParent
		    ProjectM.UI.ClanInvitedEntry clanInvitedEntry2 = _ClanParent2.ClanInvitedEntry
		    Unity.Entities.Entity clanEntity2 = clanInvitedEntry2.ClanEntity

		    ProjectM.Network.NetworkId component = base.GetComponent<ProjectM.Network.NetworkId>(clanEntity2) //(Entity entity)

		    Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.ClanEvents_Client/ClanInviteResponse>()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanClientSystem
	System.Void <InitializeClanParentUI>b__13_2()
		ProjectM.UI.ClanParent _ClanParent = this._ClanParent
		ProjectM.UI.ClanInvitedEntry clanInvitedEntry = _ClanParent.ClanInvitedEntry
		Unity.Entities.Entity clanEntity = clanInvitedEntry.ClanEntity

		System.Boolean boolean = base.HasComponent<ProjectM.Network.NetworkId>(clanEntity) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager = base.EntityManager
		    ProjectM.UI.ClanParent _ClanParent2 = this._ClanParent
		    ProjectM.UI.ClanInvitedEntry clanInvitedEntry2 = _ClanParent2.ClanInvitedEntry
		    Unity.Entities.Entity clanEntity2 = clanInvitedEntry2.ClanEntity

		    ProjectM.Network.NetworkId component = base.GetComponent<ProjectM.Network.NetworkId>(clanEntity2) //(Entity entity)

		    Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.ClanEvents_Client/ClanInviteResponse>()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanClientSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate()
		ulong local4 = 0

		jobRunWithoutJobSystemDelegate..ctor(local4, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.ClanClientSystem/ProjectM.UI.<>c__DisplayClass_FindClanMembers.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.ClanClientSystem/ProjectM.UI.<>c__DisplayClass_FindClanMembers.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.UI.ClanClientSystem/ProjectM.UI.<>c__DisplayClass_FindClanMembers.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate2
		ulong local8 = 0
		ulong local9 = 0
		System.Int32 constant20 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("FindClanMembers", {'constant20' (constant value of type System.UInt16)}, local8, local9) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>FindClanMembers_profilerMarker = intPtr
		System.Int64 local11 = 1
		Unity.Entities.EntityQueryDesc[] local12 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local12[0] = entityQueryDesc
		System.Int64 local15 = 2
		Unity.Entities.ComponentType[] local16 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.ClanInviteRequest>()
		local16[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Age>()
		local16[1] = componentType2
		entityQueryDesc.All = local16

		[instruction error - managed method being called is null]
		this.<>FindClanInvites_entityQuery = constant42
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local22 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local22, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.ClanClientSystem/ProjectM.UI.<>c__DisplayClass_FindClanInvites.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.UI.ClanClientSystem/ProjectM.UI.<>c__DisplayClass_FindClanInvites.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.UI.ClanClientSystem/ProjectM.UI.<>c__DisplayClass_FindClanInvites.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local26 = 0
		ulong local27 = 0
		System.Int32 constant52 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("FindClanInvites", {'constant52' (constant value of type System.UInt16)}, local26, local27) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>FindClanInvites_profilerMarker = intPtr2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanClientSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForFindClanInvites_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.ClanInviteRequest>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Age>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanClientSystem
	static System.Void Initialize$<>c__DisplayClass_FindClanMembers_RunWithoutJobSystem_0000048D$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanClientSystem
	static System.Void Initialize$<>c__DisplayClass_FindClanInvites_RunWithoutJobSystem_00000494$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


