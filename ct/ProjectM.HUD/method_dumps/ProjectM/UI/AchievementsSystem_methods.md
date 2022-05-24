Type: AchievementsSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementsSystem
	System.Void OnCreate()
		ulong local1 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		this._InputSystem = inputSystem

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._ServerGameBalanceSettings = constant11

		Unity.Entities.World world = base.World

		ProjectM.UI.UIDataSystem existingSystem = world.GetExistingSystem<ProjectM.UI.UIDataSystem>()
		this._UIDataSystem = existingSystem
		Unity.Entities.ComponentType[] local9 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local9[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Script_BloodAltar_TrackVBloodUnit_Shared>()
		local9[1] = componentType2

		[instruction error - managed method being called is null]
		this._BuffQuery = constant24
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementsSystem
	System.Void OnStartRunning()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		Unity.Entities.World world = base.World

		_InputSystem.AddInputContext(this, world, 514) //(IInputContext inputContext, World contextOwner, Int32 order)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementsSystem
	System.Void OnStopRunning()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		_InputSystem.RemoveInputContext(this) //(IInputContext inputContext)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementsSystem
	System.Void GetConsumedInputs(ProjectM.ControllerType controllerType, ProjectM.InputFlag& keyFlags, ProjectM.AnalogInput& analogFlags)

		if (constant1 == 0)
		endif
        
		ProjectM.UI.AchievementsParent _AchievementParent = this._AchievementParent
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_AchievementParent, local6) //(Object x, Object y)

		if (boolean == False)
            goto INSN_1825526FC
        endif
		ProjectM.UI.AchievementsParent _AchievementParent2 = this._AchievementParent

		System.Boolean isClaimButtonHovered = _AchievementParent2.IsClaimButtonHovered

		if (isClaimButtonHovered == False)
            goto INSN_1825526FC
        endif

		INSN_1825526FC:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementsSystem
	System.Void HandleInput(ProjectM.InputState inputState)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementsSystem
	System.Void OnDestroy()
		ProjectM.UI.AchievementsParent _AchievementParent = this._AchievementParent
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_AchievementParent, local3) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.AchievementsParent _AchievementParent2 = this._AchievementParent

		    UnityEngine.GameObject gameObject = _AchievementParent2.gameObject

		    UnityEngine.Object.Destroy(gameObject) //(Object obj)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementsSystem
	System.Void OnUpdate()
		ulong local2 = 0
		System.Int32 80 = 80
		ulong local4 = 0
		ProjectM.UI.AchievementsSystem/<>c__DisplayClass12_0 enumeratorInstance = new ProjectM.UI.AchievementsSystem/<>c__DisplayClass12_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this
		ProjectM.UI.UIDataSystem _UIDataSystem = this._UIDataSystem
		ProjectM.UI.UIDataSystem/UIComponents uIComponents = _UIDataSystem.UI

		System.Boolean boolean = UnityEngine.Object.op_Equality()

		if (boolean == False)
		    ProjectM.UI.AnnouncementHUDParent _AnnouncementParent = this._AnnouncementParent
		    ulong local14 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(_AnnouncementParent, local14) //(Object x, Object y)

		    if (boolean2 != False)

		        Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		        ulong local18 = 0

		        .ScheduleTimeInitialize(this, enumeratorInstance) //(AchievementsSystem componentSystem, <>c__DisplayClass12_0 displayClass)

		        base.CompleteDependency()
		        Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		        Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.AchievementsSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		        Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		        Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.AchievementsSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0>(local18, <>OnUpdate_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		        System.Int64 local26 = 1

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local18) //(IntPtr markerPtr)

		        if (constant58 != 0)
                    goto INSN_182553A6A
                endif

		        if (local26 != 0)
		            System.UInt32 local29 = local26 - 1
		        endif
                

		        [instruction error - managed method being called is null]
		    endif
            
		    ProjectM.UI.AchievementsParent _AchievementParent = this._AchievementParent
		    ulong local33 = 0

		    System.Boolean boolean3 = UnityEngine.Object.op_Equality(_AchievementParent, local33) //(Object x, Object y)

		    if (boolean3 == False)
                goto INSN_1825534A3
            endif
		    ProjectM.UI.AnnouncementHUDParent _AnnouncementParent2 = this._AnnouncementParent
		    ulong local37 = 0

		    System.Boolean boolean4 = UnityEngine.Object.op_Inequality(_AnnouncementParent2, local37) //(Object x, Object y)

		    if (boolean4 == False)
                goto INSN_1825534A3
            endif
		    ProjectM.UI.UIDataSystem _UIDataSystem2 = this._UIDataSystem
		    ProjectM.UI.UIDataSystem/UIComponents uIComponents2 = _UIDataSystem2.UI
		      = uIComponents2.
		      = uIComponents2.

		    ProjectM.UI.AchievementsParent achievementsParent = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.AchievementsParent>()
		    this._AchievementParent = achievementsParent
		    ProjectM.UI.AchievementsParent _AchievementParent2 = this._AchievementParent

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    Unity.Entities.World world = base.World

		    ProjectM.PrefabCollectionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionSystem>()

		    Unity.Entities.World world2 = base.World

		    ProjectM.UI.UIDataSystem existingSystem2 = world2.GetExistingSystem<ProjectM.UI.UIDataSystem>()
		    _AchievementParent2._EntityManager = entityManager
		    _AchievementParent2._PrefabCollectionSystem = existingSystem

		    Unity.Entities.World world3 = .World

		    ProjectM.GameDataSystem existingSystem3 = world3.GetExistingSystem<ProjectM.GameDataSystem>()
		    _AchievementParent2._GameDataSystem = existingSystem3
		    _AchievementParent2._UIDataSystem = existingSystem2
		    ProjectM.UI.AchievementsParent _AchievementParent3 = this._AchievementParent
		    ProjectM.UI.AchievementsCollection allAchievementsCollection = _AchievementParent3.AllAchievementsCollection
		    System.Collections.Generic.List`1<ProjectM.AchievementAuthoring> entries = allAchievementsCollection.Entries
		    System.Int32 _size = entries._size
		    System.Collections.Generic.List`1<ProjectM.AchievementInProgressElement> list = new System.Collections.Generic.List`1<ProjectM.AchievementInProgressElement>()

		    list..ctor(_size) //(Int32 capacity)
		    _AchievementParent3.<AchievementSubTasksInProgress>k__BackingField = list
		    ProjectM.UI.AchievementsParent _AchievementParent4 = this._AchievementParent
		    System.Collections.Generic.List`1<ProjectM.UI.AchievementEntry> achievementEntries = _AchievementParent4.AchievementEntries

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean5 = .MoveNext()

		    if (boolean5 == False)
                goto INSN_18255343A
            endif
		    ProjectM.UI.AchievementsSystem/<>c__DisplayClass12_1 enumeratorInstance2 = new ProjectM.UI.AchievementsSystem/<>c__DisplayClass12_1()

		    enumeratorInstance2..ctor()
		    enumeratorInstance2.CS$<>8__locals1 = enumeratorInstance
		    enumeratorInstance2.achievementEntry = local2
		    ProjectM.UI.AchievementEntry achievementEntry = enumeratorInstance2.achievementEntry
		    ProjectM.UI.SimpleStunButton claimButton = achievementEntry.ClaimButton
		    ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick = claimButton.m_OnClick
		    UnityEngine.Events.UnityAction unityAction = new UnityEngine.Events.UnityAction()

		    unityAction..ctor(enumeratorInstance2, {'<OnUpdate>b__2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    m_OnClick.AddListener(unityAction) //(UnityAction call)

		    INSN_18255343A:
		    local4 += 1

		    .Dispose()

		    if (unityAction != 0)
                goto INSN_182553A8B
            endif

		    if (local4 == 0)
                goto INSN_1825534A3
            endif
		    System.Int32 -1 = 4294967295

		    INSN_1825534A3:
		    ProjectM.UI.AchievementsSystem/<>c__DisplayClass12_0 cS$<>8__locals1 = enumeratorInstance2.CS$<>8__locals1

		    .CopyBufferToList<ProjectM.AchievementInProgressElement>()

		    .CopyBufferToList<ProjectM.AchievementClaimedElement>()

		    .CopyBufferToList<ProjectM.AchievementDiscoveredElement>()
		      = cS$<>8__locals1.
		    enumeratorInstance.allVBloods = cS$<>8__locals1
		    System.Collections.Generic.HashSet`1<ProjectM.VBloodClientDataTesting> allVBloods = enumeratorInstance.allVBloods

		    if (allVBloods == 0)
                goto INSN_182553673
            endif

		    if ( != 0)
                goto INSN_182553673
            endif

		    [instruction error - managed method being called is null]
		    ulong local79 = 0

		    .ScheduleTimeInitialize()

		    .CompleteDependency()
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.UI.AchievementsSystem/ProjectM.UI.<>c__DisplayClass_InitializeVBloodSources.s_RunWithoutJobSystemDelegateFieldNoBurst

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.AchievementsSystem/ProjectM.UI.<>c__DisplayClass_InitializeVBloodSources>()
		    local74 += 1

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local79) //(IntPtr markerPtr)

		    if (local75 != 0)
                goto INSN_182553A96
            endif

		    if (local74 == 0)
                goto INSN_182553660
            endif
		    System.Int32 local87 = local74 - 1

		    INSN_182553660:

		    .WriteToDisplayClass(enumeratorInstance) //(<>c__DisplayClass12_0 displayClass)

		    INSN_182553673:
		    ulong local89 = 0
		    enumeratorInstance.closestVBloodAchievement = local89
		     += 24

		    System.Boolean hasLocalControlled = .HasLocalControlled

		    if (hasLocalControlled == False)
                goto INSN_1825538CF
            endif

		    System.Boolean boolean6 = .HasSingleton()

		    if (boolean6 == False)
                goto INSN_1825538CF
            endif
		    ProjectM.UI.AchievementsSystem/<>c__DisplayClass12_2 enumeratorInstance3 = new ProjectM.UI.AchievementsSystem/<>c__DisplayClass12_2()

		    enumeratorInstance3..ctor()
		    enumeratorInstance3.CS$<>8__locals2 = enumeratorInstance

		    T singleton = .GetSingleton()
		      = .
		      = .
		    enumeratorInstance3.playerPosition = constant104
		    enumeratorInstance3.playerPosition.y = 
		    enumeratorInstance3.closestDistance = 3.4028235E+38
		    System.Int64 local98 = 0x38000000
		    local98 += constant156
		    enumeratorInstance3.maxDistance = local100

		    [instruction error - managed method being called is null]
		    System.Int32 80 = 80

		    .ScheduleTimeInitialize()

		    .CompleteDependency()
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.UI.AchievementsSystem/ProjectM.UI.<>c__DisplayClass_UpdateClosestVBloodAchievement.s_RunWithoutJobSystemDelegateFieldNoBurst

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.AchievementsSystem/ProjectM.UI.<>c__DisplayClass_UpdateClosestVBloodAchievement>()
		    local87 += 1
		    ulong local108 = 0

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (local100 != 0)
                goto INSN_182553AE9
            endif

		    if (local87 == 0)
                goto INSN_1825538BC
            endif
		    System.Int32 local110 = local87 - 1
		    local87 = local110
		    if ( == 0x450) local87 = local110

		    INSN_1825538BC:

		    .WriteToDisplayClass(enumeratorInstance3) //(<>c__DisplayClass12_2 displayClass)

		    INSN_1825538CF:
		    ProjectM.PrefabGUID closestVBloodAchievement = enumeratorInstance.closestVBloodAchievement
		    closestVBloodAchievement. = local108

		    Unity.Collections.NativeArray`1<ProjectM.Buff> nativeArray = .ToComponentDataArray<ProjectM.Buff>()

		    Unity.Collections.NativeArray`1<ProjectM.Script_BloodAltar_TrackVBloodUnit_Shared> nativeArray2 = .ToComponentDataArray<ProjectM.Script_BloodAltar_TrackVBloodUnit_Shared>()

		    if (local108 < )
		        System.Int32 0 = 0

		        [instruction error - managed method being called is null]

		        if (local116 == 0)
		            local108 += 1
		        endwhile
                
		        goto INSN_1825539E3
                
		        local108 += local108
		        local120. = local119
		        local87 += 1
		    else
		        local87 += 1
		    endif
            
		    throw new System.MissingMethodException()

		    if (local100 != 0)
                goto INSN_182553B06
            endif

		    if (local87 == 0)
                goto INSN_182553A2B
            endif
		    System.Int32 local125 = local87 - 1

		    if ( != 0x56E)
                goto INSN_182553A2B
            endif

		    INSN_182553A2B:
		    throw new System.MissingMethodException()

		    if (local100 != 0)
                goto INSN_182553B11
            endif
		endif
        
		return

		INSN_182553A6A:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_182553A8B:

		INSN_182553A96:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementsSystem
	System.Void CopyBufferToList(Unity.Entities.Entity localUserEntity, System.Collections.Generic.List`1<T> toFill)
		ulong local3 = 0
		ulong local4 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.AchievementOwner>(entityManager, localUserEntity, local3) //(EntityManager entityManager, Entity entity, T& component)

		if (boolean != False)

		    System.Boolean boolean2 = .TryGetSyncedEntity(local4) //(Entity& entity)

		    if (boolean2 != False)

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager
		          = entityManager2.

		        System.Boolean boolean3 = .HasComponent(local4) //(Entity entity)

		        if (boolean3 != False)

		            Unity.Entities.EntityManager entityManager3 = base.EntityManager
		              = entityManager3.

		            [instruction error - managed method being called is null]
		              = entityManager3.

		            [instruction error - managed method being called is null]

		            if (entityManager3 > 0)
		                  = entityManager3.

		                [instruction error - managed method being called is null]
		                Unity.Entities.EntityDataAccess* local16 = entityManager3.m_EntityDataAccess

		                System.Boolean boolean4 = EntityManagerExtensions.TryGetComponentData<ProjectM.AchievementOwner>()
		                local4 += 1
		                  = boolean4.

		                [instruction error - managed method being called is null]
		            endif
                    
		            return
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementsSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementsSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.AnnouncementHUDParent>()
		local5[0] = componentType
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob0_entityQuery = constant34
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local10 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local10, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.AchievementsSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local11 = 0
		ulong local12 = 0
		ulong local13 = 0
		System.Int32 constant40 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant40' (constant value of type System.UInt16)}, local11, local13) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr

		Unity.Entities.EntityQuery entityQuery = ProjectM.UI.AchievementsSystem.<>GetEntityQuery_ForInitializeVBloodSources_From()
		this.<>InitializeVBloodSources_entityQuery = constant42
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local19 = 0

		jobChunkRunWithoutJobSystemDelegate2..ctor(local19, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.AchievementsSystem/ProjectM.UI.<>c__DisplayClass_InitializeVBloodSources.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		System.Int32 constant48 = 1
		ulong local20 = 0
		ulong local21 = 0

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("InitializeVBloodSources", {'constant48' (constant value of type System.UInt16)}, local20, local21) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>InitializeVBloodSources_profilerMarker = intPtr2

		Unity.Entities.EntityQuery entityQuery2 = ProjectM.UI.AchievementsSystem.<>GetEntityQuery_ForUpdateClosestVBloodAchievement_From()
		this.<>UpdateClosestVBloodAchievement_entityQuery = constant50
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local27 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local27, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.AchievementsSystem/ProjectM.UI.<>c__DisplayClass_UpdateClosestVBloodAchievement.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		System.Int32 constant56 = 1
		ulong local28 = 0
		ulong local29 = 0

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("UpdateClosestVBloodAchievement", {'constant56' (constant value of type System.UInt16)}, local28, local29) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>UpdateClosestVBloodAchievement_profilerMarker = intPtr3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.AnnouncementHUDParent>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForInitializeVBloodSources_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Hideable>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.Prefab>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.VBloodConsumeSource>()
		local4[2] = componentType3
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.PlayerCharacter>()
		local8[0] = componentType4
		entityQueryDesc.None = local8

		[instruction error - managed method being called is null]
		componentSystem. = constant38
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForUpdateClosestVBloodAchievement_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Hideable>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.VBloodConsumeSource>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<Unity.Transforms.Translation>()
		local4[2] = componentType3
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.PlayerCharacter>()
		local8[0] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Dead>()
		local8[1] = componentType5

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadWrite<Unity.Entities.Prefab>()
		local8[2] = componentType6
		entityQueryDesc.None = local8

		[instruction error - managed method being called is null]
		componentSystem. = constant44
		return componentSystem
		throw new System.NullReferenceException()


