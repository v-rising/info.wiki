Type: EquipItemSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.EquipItemSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.CollisionSystem existingSystem2 = world2.GetExistingSystem<ProjectM.CollisionSystem>()
		this._CollisionSystem = existingSystem2

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._ServerDebugSettings = constant22

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor2 = SingletonAccessor`1.Create()
		this._BalanceSettings = constant25

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor3 = SingletonAccessor`1.Create()
		this._DayNightCycle = constant28

		Unity.Entities.EntityManager entityManager4 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor4 = SingletonAccessor`1.Create()
		this._ServerTime = constant32
		Unity.Entities.ComponentType[] local19 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.EquipItemEvent>()
		local19[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local19[1] = componentType2

		[instruction error - managed method being called is null]
		this._EventQuery = constant41
		Unity.Entities.ComponentType[] local23 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EquipmentImpairedBuff>()
		local23[0] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local23[1] = componentType4

		[instruction error - managed method being called is null]
		Unity.Entities.EntityQuery _EventQuery = this._EventQuery
		this._EquipmentImpairedBuffs = constant50

		base.RequireForUpdate(_EventQuery) //(EntityQuery query)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipItemSystem
	static System.Boolean CanChangeEquipement(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity character, Unity.Entities.Entity itemEntity)
		ulong local4 = 0

		System.Boolean boolean = .HasComponent<ProjectM.ReplaceAbilityOnSlotBuff>(itemEntity) //(Entity entity)
		ulong local6 = 0

		if (boolean != False)

		    ProjectM.AbilityBar_Shared componentData = .GetComponentData<ProjectM.AbilityBar_Shared>(itemEntity) //(Entity entity)

		    Unity.Entities.DynamicBuffer`1<ProjectM.ReplaceAbilityOnSlotBuff> buffer = .GetBuffer<ProjectM.ReplaceAbilityOnSlotBuff>(itemEntity) //(Entity entity)

		    Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupSlotBuffer> buffer2 = .GetBuffer<ProjectM.AbilityGroupSlotBuffer>(itemEntity) //(Entity entity)

		    System.Int32 length = .Length

		    if (length > 0)

		        T item = .Item

		        T item2 = .Item
		          = .

		        ProjectM.AbilityGroupSlot componentData2 = .GetComponentData<ProjectM.AbilityGroupSlot>()

		        System.Boolean isCasting = .IsCasting()

		        if (isCasting != False)

		            [instruction error - managed method being called is null]

		            if (isCasting != False)
                        goto INSN_184A3C889
                    endif
		        endif
                
		        local6 += 1

		        System.Int32 length2 = .Length
		    endif
            

		    System.Boolean boolean2 = .HasComponent<ProjectM.AttachedBuffer>(character) //(Entity entity)

		    if (boolean2 == False)
                goto INSN_184A3C86E
            endif

		    Unity.Entities.DynamicBuffer`1<ProjectM.AttachedBuffer> buffer3 = .GetBuffer<ProjectM.AttachedBuffer>(character) //(Entity entity)

		    System.Int32 length3 = .Length

		    if (length3 <= 0)
                goto INSN_184A3C86E
            endif

		    T item3 = .Item
		      = .

		    System.Boolean boolean3 = .HasComponent<ProjectM.BlockEquipmentSwapping>()

		    if (boolean3 != False)
                goto INSN_184A3C889
            endif
		    local6 += 1

		    System.Int32 length4 = .Length

		    INSN_184A3C86E:
		    return True

		    INSN_184A3C889:



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipItemSystem
	System.Void OnUpdate()
		ulong local5 = 0
		System.Int32 104 = 104
		ulong local9 = 0
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap
		ProjectM.CollisionSystem _CollisionSystem = this._CollisionSystem

		Unity.Physics.CollisionWorld collisionWorldAndComplete = _CollisionSystem.GetCollisionWorldAndComplete()
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		ulong local19 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)
		ulong local20 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<ProjectM.Buff> nativeArray = .ToComponentDataArray<ProjectM.Buff>()

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		System.Int32 104 = 104

		[instruction error - managed method being called is null]

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		.Execute(this, <>OnUpdate_LambdaJob0_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)
		System.Int64 local33 = 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant40 == 0)

		    if (local33 != 0)
		        System.UInt32 local35 = local33 - 1
		    endif
            

		    [instruction error - managed method being called is null]
		    ulong local37 = 0
		    System.Int32 3 = 3

		    ..ctor(3) //(Allocator label)
		    System.Int64 local39 = 4
		    System.UInt32 local40 = local39 - 1

		    ..ctor()

		    ProjectM.GameplayConditionChecker gameplayConditionChecker = ProjectM.GameplayConditionChecker.Create()

		    [instruction error - managed method being called is null]

		    .ScheduleTimeInitialize()

		    .CompleteDependency()
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.EquipItemSystem/ProjectM.<>c__DisplayClass_CreateEventOnItemEquipped.s_RunWithoutJobSystemDelegateFieldNoBurst

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.EquipItemSystem/ProjectM.<>c__DisplayClass_CreateEventOnItemEquipped>()

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (constant72 != 0)
                goto INSN_184A3D5BD
            endif

		    .WriteToDisplayClass(local19) //(<>c__DisplayClass10_0& displayClass)

		    Unity.Entities.EntityManager entityManager = .EntityManager

		    Unity.Collections.NativeArray`1<T> nativeArray2 = .AsArray()

		    ProjectM.Shared.DestroyUtility.Destroy()

		    Unity.Entities.EntityManager entityManager2 = .EntityManager

		    [instruction error - managed method being called is null]

		    .Dispose()

		    .Dispose()

		    .Dispose()

		    .Dispose()
		    throw new System.MissingMethodException()
		    return
		    throw new System.NullReferenceException()
		endif
        

		INSN_184A3D5BD:



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipItemSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipItemSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.EquipItemEvent>()
		local5[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local5[1] = componentType2
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		ulong local9 = 0
		ulong local10 = 0
		System.Int32 constant33 = 1
		this.<>OnUpdate_LambdaJob0_entityQuery = constant32

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant33' (constant value of type System.UInt16)}, local9, local10) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		Unity.Entities.EntityQueryDesc[] local12 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local12[0] = entityQueryDesc2
		Unity.Entities.ComponentType[] local15 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CreateGameplayEventOnItemEquipped>()
		local15[0] = componentType3
		entityQueryDesc2.All = local15

		[instruction error - managed method being called is null]
		this.<>CreateEventOnItemEquipped_entityQuery = constant55
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local20 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local20, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.EquipItemSystem/ProjectM.<>c__DisplayClass_CreateEventOnItemEquipped.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local21 = 0
		ulong local22 = 0
		System.Int32 constant61 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("CreateEventOnItemEquipped", {'constant61' (constant value of type System.UInt16)}, local21, local22) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>CreateEventOnItemEquipped_profilerMarker = intPtr2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipItemSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.EquipItemEvent>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipItemSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForCreateEventOnItemEquipped_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.CreateGameplayEventOnItemEquipped>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()


