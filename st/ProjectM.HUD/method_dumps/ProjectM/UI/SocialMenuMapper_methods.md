Type: SocialMenuMapper


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SocialMenuMapper
	System.Void OnCreate()
		ulong local1 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		this._InputSystem = inputSystem

		Unity.Entities.World world = base.World

		ProjectM.UI.UIDataSystem existingSystem = world.GetExistingSystem<ProjectM.UI.UIDataSystem>()
		this._UIDataSystem = existingSystem
		Unity.Entities.ComponentType[] local6 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'SocialMenu' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local6[0] = componentType

		[instruction error - managed method being called is null]
		this._Query = constant25

		base.RequireForUpdate()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._ServerGameBalanceSettings = constant30
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SocialMenuMapper
	System.Void OnStartRunning()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		ProjectM.InputSystem _InputSystem = this._InputSystem

		Unity.Entities.World world = base.World

		_InputSystem.AddInputContext(this, world, 524) //(IInputContext inputContext, World contextOwner, Int32 order)

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local8 = 0

		.ScheduleTimeInitialize(this) //(SocialMenuMapper componentSystem)

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnStartRunning_LambdaJob0_entityQuery = this.<>OnStartRunning_LambdaJob0_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.SocialMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>OnStartRunning_LambdaJob0_profilerMarker = this.<>OnStartRunning_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.SocialMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0>(local8, <>OnStartRunning_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local8) //(IntPtr markerPtr)

		if (constant18 == 0)

		    UnityEngine.GameObject gameObject = .gameObject
		    ulong local19 = 0

		    StunShared.UI.UIHelper.SetActive(gameObject, local19) //(GameObject gameObject, Boolean isActive)
		      = s_RunWithoutJobSystemDelegateFieldNoBurst.
		    System.Action`1<System.Int32> action = new System.Action`1<System.Int32>()

		    action..ctor()
		    s_RunWithoutJobSystemDelegateFieldNoBurst.method_info = action
		      = s_RunWithoutJobSystemDelegateFieldNoBurst.
		    System.Action`1<System.Int32> action2 = new System.Action`1<System.Int32>()

		    action2..ctor()
		    s_RunWithoutJobSystemDelegateFieldNoBurst.data = action2
		    return
		    throw new System.NullReferenceException()
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SocialMenuMapper
	System.Void HandleMemberEntryClicked(System.Int32 itemIndex)
		ulong local3 = 0
		ProjectM.UI.SocialMenuMapper/<>c__DisplayClass10_0 enumeratorInstance = new ProjectM.UI.SocialMenuMapper/<>c__DisplayClass10_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this
		ProjectM.UI.SocialMenu _Menu = this._Menu
		ProjectM.UI.SocialMenu_MemberContextMenu entryParent = _Menu.SocialMenuMemberEntryData.EntryParent

		UnityEngine.Transform transform = entryParent.transform

		System.Collections.IEnumerator enumerator = transform.GetEnumerator()

		if (local3 < local12)
		    local3 += local3
		    local3 += 1
		endif
        
		  = enumerator.

		if (enumerator == 0)
            goto INSN_180C40DE1
        endif

		if (local3 >= local14)
            goto INSN_180C40CD7
        endif
		local3 += local3
		local3 += 1

		INSN_180C40CD7:
		  = local3.
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		if ( != Transform)
            goto INSN_180C40D61
        endif
		 += Transform
		//UNKNOWN CLASS OFFSET READ HERE
		local3 += 312
		local3 += constant25
		 += Transform
		//UNKNOWN CLASS OFFSET READ HERE
		local3 += 328
		local3 += constant25

		INSN_180C40D61:
		ulong local17 = 0

		if (local3 == 0)
            goto INSN_180C410A4
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if ( != Transform)
            goto INSN_180C40D96
        endif

		INSN_180C40D96:
		ulong local19 = 0

		if (local3 == 0)
            goto INSN_180C4109C
        endif

		UnityEngine.GameObject gameObject = local3.gameObject

		UnityEngine.Object.Destroy(gameObject) //(Object obj)
		endwhile
    
		goto INSN_180C410B1
    
		ulong local24 = 0

		if (local3 == 0)
        goto INSN_180C40E7E
    endif

		if (local24 >= local25)
        goto INSN_180C40E67
    endif
		local24 += local24
		local24 += 1

		INSN_180C40E67:
		  = local24.

		INSN_180C40E7E:

		if (local23 != 0)
        goto INSN_180C410B7
    endif
		 += IDisposable
		local24 += 312
		local24 += constant44
		  = local24.

		System.Boolean boolean = local3.TryGetEntry()

		if (boolean == False)
        goto INSN_180C4107E
    endif

		Unity.Entities.EntityManager entityManager = .EntityManager
		ProjectM.UI.SocialMenu_MemberEntry clickedEntry = enumeratorInstance.clickedEntry
		Unity.Entities.Entity userEntity = clickedEntry.UserEntity

		ProjectM.ClanRole componentData = .GetComponentData<ProjectM.ClanRole>(userEntity) //(Entity entity)
		ulong local33 = 0

		Unity.Entities.EntityManager entityManager2 = .EntityManager
		  = local33.

		ProjectM.ClanRole componentData2 = .GetComponentData<ProjectM.ClanRole>(local33) //(Entity entity)
		  = componentData2.
		System.Action action = new System.Action()

		action..ctor(enumeratorInstance, {'<HandleMemberEntryClicked>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.AddContextMenuItem()
		  = action.
		System.Action action2 = new System.Action()

		action2..ctor(enumeratorInstance, {'<HandleMemberEntryClicked>b__1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.AddContextMenuItem()

		UnityEngine.Transform transform2 = .transform

		UnityEngine.Vector3 mousePosition = UnityEngine.Input.mousePosition
		System.Single single = mousePosition.z

		transform2.set_position()
		  = transform2.

		UnityEngine.GameObject gameObject2 = transform2.gameObject
		System.Int64 local51 = 1

		StunShared.UI.UIHelper.SetActive(gameObject2, local51) //(GameObject gameObject, Boolean isActive)

		INSN_180C4107E:
		return
		throw new System.NullReferenceException()

		INSN_180C4109C:

		INSN_180C410A4:
		throw new System.NullReferenceException()

		INSN_180C410B1:
		throw new System.NullReferenceException()

		INSN_180C410B7:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SocialMenuMapper
	System.Void AddContextMenuItem(StunLocalization.LocalizationKey text, System.Boolean interactable, System.Action onClick)
		ProjectM.UI.SocialMenuMapper/<>c__DisplayClass11_0 enumeratorInstance = new ProjectM.UI.SocialMenuMapper/<>c__DisplayClass11_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this
		ProjectM.UI.SocialMenu _Menu = this._Menu
		ProjectM.UI.SocialMenu/SocialMenuMemberData socialMenuMemberEntryData = _Menu.SocialMenuMemberEntryData

		ProjectM.UI.SocialMenu_MemberContextMenuEntry socialMenu_MemberContextMenuEntry = UnityEngine.Object.Instantiate<ProjectM.UI.SocialMenu_MemberContextMenuEntry>()
		enumeratorInstance.instance = socialMenu_MemberContextMenuEntry
		ProjectM.UI.SocialMenu _Menu2 = this._Menu
		ProjectM.UI.SocialMenu_MemberContextMenuEntry instance = enumeratorInstance.instance
		ProjectM.UI.SocialMenu_MemberContextMenu entryParent = _Menu2.SocialMenuMemberEntryData.EntryParent

		UnityEngine.Transform transform = entryParent.transform
		LocalizedText text = instance.Text

		text.Set()

		UnityEngine.Transform transform2 = instance.transform
		ulong local20 = 0

		transform2.SetParent(transform, local20) //(Transform parent, Boolean worldPositionStays)
		instance.<OnClick>k__BackingField = onClick
		ProjectM.UI.SimpleStunButton _Button = instance._Button

		_Button.interactable = interactable
		ProjectM.UI.SocialMenu_MemberContextMenuEntry instance2 = enumeratorInstance.instance
		System.Action onLeftClicked = instance2.OnLeftClicked
		System.Action action = new System.Action()

		action..ctor(enumeratorInstance, {'<AddContextMenuItem>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		System.Delegate delegate = System.Delegate.Combine(onLeftClicked, action) //(Delegate a, Delegate b)
		ulong local29 = 0

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_180C40932
            endif
		endif
        
		instance2.OnLeftClicked = local29
		throw new System.NullReferenceException()

		INSN_180C40932:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SocialMenuMapper
	System.Void ChangeMute(Unity.Entities.Entity userEntity, System.Boolean mute)
		ulong local4 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		ProjectM.Controller componentData = this.GetComponentData<ProjectM.Controller>(local4) //(Entity entity)
		ulong local7 = 0

		System.Boolean boolean = this.TryGetSyncedEntity(local4) //(Entity& entity)
		ulong local10 = 0

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		ProjectM.CharacterVoiceActivity componentData2 = this.GetComponentData<ProjectM.CharacterVoiceActivity>(local10) //(Entity entity)
		ulong local13 = 0

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		this.SetComponentData<ProjectM.CharacterVoiceActivity>(local13, local7) //(Entity entity, T componentData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SocialMenuMapper
	System.Void HandleMemberContextMenuEntryClicked(ProjectM.UI.SocialMenu_MemberContextMenuEntry entry)
		ProjectM.UI.SimpleStunButton _Button = entry._Button

		if ( != 0)
		    System.Action OnClick = entry.<OnClick>k__BackingField

		    OnClick.Invoke()
		    ProjectM.UI.SocialMenu _Menu = this._Menu
		    ProjectM.UI.SocialMenu_MemberContextMenu entryParent = _Menu.SocialMenuMemberEntryData.EntryParent

		    UnityEngine.GameObject gameObject = entryParent.gameObject
		    ulong local10 = 0

		    StunShared.UI.UIHelper.SetActive(gameObject, local10) //(GameObject gameObject, Boolean isActive)
		    return
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SocialMenuMapper
	System.Void OnStopRunning()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		_InputSystem.RemoveInputContext(this) //(IInputContext inputContext)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SocialMenuMapper
	System.Void GetConsumedInputs(ProjectM.ControllerType controllerType, ProjectM.InputFlag& keyFlags, ProjectM.AnalogInput& analogFlags)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SocialMenuMapper
	System.Void HandleInput(ProjectM.InputState inputState)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SocialMenuMapper
	System.Void OnUpdate()
		ulong local2 = 0
		ulong local3 = 0
		System.Int64 local4 = 256
		ulong local5 = 0
		System.Int32 4 = 4
		System.Int32 3 = 3

		..ctor(4, 3) //(Int32 initialCapacity, Allocator allocator)
		ulong local6 = 0

		ProjectM.TeamChecker local7 = ProjectM.TeamChecker.Create()
		System.Int32 2 = 2
		System.Int32 local8 = local7._GetUnitTeam.m_TypeIndex



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SocialMenuMapper
	System.Void UpdateProximityMembers()
		System.Int32 96 = 96
		ulong local3 = 0
		ProjectM.UI.SocialMenuMapper/<>c__DisplayClass18_0 enumeratorInstance = new ProjectM.UI.SocialMenuMapper/<>c__DisplayClass18_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this
		System.Collections.Generic.List`1<ProjectM.UI.SocialMenu_MemberEntry/Data> _SocialMembers = this._SocialMembers

		_SocialMembers.Clear()
		ulong local7 = 0

		System.Boolean boolean = base.HasSingleton<ProjectM.Network.LocalUser>()

		if (boolean != False)

		    Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    ProjectM.Controller componentData = .GetComponentData<ProjectM.Controller>()
		    System.Int32 version = componentData.PreviouslyControlled.Version

		    System.Boolean boolean2 = .TryGetSyncedEntity()

		    if (boolean2 == False)
                goto INSN_180C42490
            endif

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager
		    Unity.Entities.Entity localPlayer = enumeratorInstance.localPlayer

		    System.Boolean boolean3 = .Exists(localPlayer) //(Entity entity)
		else
		    ulong local23 = 0

		    [instruction error - managed method being called is null]
		    ulong local24 = 0

		    [instruction error - managed method being called is null]
		    enumeratorInstance.localPlayer = boolean
		endif
        

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		System.Boolean boolean4 = EntityManagerExtensions.TryGetComponentData<Unity.Transforms.Translation>()

		if (boolean4 == False)
            goto INSN_180C4264C
        endif

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		System.Int32 96 = 96

		.ScheduleTimeInitialize(this, enumeratorInstance) //(SocialMenuMapper componentSystem, <>c__DisplayClass18_0 displayClass)

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>UpdateProximityMembers_LambdaJob0_entityQuery = this.<>UpdateProximityMembers_LambdaJob0_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.SocialMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateProximityMembers_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>UpdateProximityMembers_LambdaJob0_profilerMarker = this.<>UpdateProximityMembers_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.SocialMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateProximityMembers_LambdaJob0>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (local3 != 0)
            goto INSN_180C426A8
        endif

		.WriteToDisplayClass(enumeratorInstance) //(<>c__DisplayClass18_0 displayClass)
		System.Comparison`1<ProjectM.UI.SocialMenu_MemberEntry/Data> <>9__18_1 = ProjectM.UI.SocialMenuMapper/<>c.<>9__18_1

		if (<>9__18_1 != 0)
            goto INSN_180C4261A
        endif
		ProjectM.UI.SocialMenuMapper/<>c <>c = ProjectM.UI.SocialMenuMapper/<>c.<>9
		System.Comparison`1<ProjectM.UI.SocialMenu_MemberEntry/Data> comparison = new System.Comparison`1<ProjectM.UI.SocialMenu_MemberEntry/Data>()

		comparison..ctor(<>c, {'<UpdateProximityMembers>b__18_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 8
		ProjectM.UI.SocialMenuMapper/<>c.<>9 = comparison

		INSN_180C4261A:

		local3.Sort(comparison) //(Comparison`1 comparison)
		  = local3.

		INSN_180C4264C:

		local3.Refresh()
		return
		throw new System.NullReferenceException()

		INSN_180C426A8:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SocialMenuMapper
	System.Boolean TryGetLocalPlayer(Unity.Entities.Entity& localPlayer, Unity.Entities.Entity& localUser)
		ulong local3 = 0

		System.Boolean boolean = base.HasSingleton<ProjectM.Network.LocalUser>()

		if (boolean != False)

		    Unity.Entities.Entity singletonEntity = .GetSingletonEntity()
		    localUser.Index = singletonEntity

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    ProjectM.Controller componentData = .GetComponentData<ProjectM.Controller>()
		    System.Int32 version = componentData.PreviouslyControlled.Version

		    System.Boolean boolean2 = .TryGetSyncedEntity(localPlayer) //(Entity& entity)

		    if (boolean2 == False)
                goto INSN_180C41E4B
            endif

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    System.Boolean boolean3 = .Exists()
		    return boolean3
		endif
        
		ulong local18 = 0

		[instruction error - managed method being called is null]
		ulong local19 = 0
		localUser.Index = boolean

		[instruction error - managed method being called is null]
		localPlayer.Index = boolean

		INSN_180C41E4B:
		ulong local20 = 0
		return local20



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SocialMenuMapper
	System.Void .ctor()
		System.Collections.Generic.List`1<ProjectM.UI.SocialMenu_MemberEntry/Data> list = new System.Collections.Generic.List`1<ProjectM.UI.SocialMenu_MemberEntry/Data>()

		list..ctor()
		this._SocialMembers = list

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SocialMenuMapper
	System.Void <OnStartRunning>b__9_0(Unity.Entities.Entity entity, ProjectM.UI.SocialMenu menu)
		ProjectM.UI.SocialMenu _Menu = this._Menu
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_Menu, local5) //(Object x, Object y)

		if (boolean == False)
		    this._Menu = menu
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SocialMenuMapper
	System.Void <OnStartRunning>b__9_1(System.Int32 itemIndex)

		this.HandleMemberEntryClicked(itemIndex) //(Int32 itemIndex)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SocialMenuMapper
	System.Void <OnStartRunning>b__9_2(System.Int32 itemIndex)

		this.HandleMemberEntryClicked(itemIndex) //(Int32 itemIndex)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SocialMenuMapper
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.SocialMenu>()
		local5[0] = componentType
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		this.<>OnStartRunning_LambdaJob0_entityQuery = constant33
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local10 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local10, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.SocialMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local11 = 0
		ulong local12 = 0
		System.Int32 constant39 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnStartRunning_LambdaJob0", {'constant39' (constant value of type System.UInt16)}, local11, local12) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnStartRunning_LambdaJob0_profilerMarker = intPtr
		Unity.Entities.EntityQueryDesc[] local14 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local14[0] = entityQueryDesc2
		Unity.Entities.ComponentType[] local17 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CharacterVoiceActivity>()
		local17[0] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ControlledBy>()
		local17[1] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local17[2] = componentType4
		entityQueryDesc2.All = local17

		[instruction error - managed method being called is null]
		this.<>UpdateProximityMembers_LambdaJob0_entityQuery = constant66
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local24 = 0

		jobChunkRunWithoutJobSystemDelegate2..ctor(local24, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.SocialMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateProximityMembers_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local25 = 0
		ulong local26 = 0
		System.Int32 constant72 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("UpdateProximityMembers_LambdaJob0", {'constant72' (constant value of type System.UInt16)}, local25, local26) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>UpdateProximityMembers_LambdaJob0_profilerMarker = intPtr2
		Unity.Entities.ComponentType[] local28 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalUser>()
		local28[0] = componentType5

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_LocalUser_16 = constant82
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SocialMenuMapper
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnStartRunning_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.SocialMenu>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SocialMenuMapper
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForUpdateProximityMembers_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.CharacterVoiceActivity>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ControlledBy>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[2] = componentType3
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()


