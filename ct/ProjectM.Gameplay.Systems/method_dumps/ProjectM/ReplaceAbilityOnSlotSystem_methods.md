Type: ReplaceAbilityOnSlotSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceAbilityOnSlotSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.ModificationSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.ModificationSystem>()
		this._ModificationSystem = orCreateSystem

		Unity.Entities.World world2 = base.World

		ProjectM.CollisionSystem orCreateSystem2 = world2.GetOrCreateSystem<ProjectM.CollisionSystem>()
		this._CollisionSystem = orCreateSystem2

		Unity.Entities.World world3 = base.World

		ProjectM.PrefabCollectionSystem orCreateSystem3 = world3.GetOrCreateSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = orCreateSystem3

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._ServerDebugSettings = constant21

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor2 = SingletonAccessor`1.Create()
		this._DayNightCycle = constant24

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor3 = SingletonAccessor`1.Create()
		this._ServerTime = constant27

		Unity.Entities.EntityManager entityManager4 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor4 = SingletonAccessor`1.Create()
		this._BalanceSettings = constant30
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceAbilityOnSlotSystem
	System.Void OnDestroy()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceAbilityOnSlotSystem
	System.Void OnUpdate()
		System.Int64 local1 = 0x1FA0
		ulong local3 = 0
		System.Int64 local4 = 240
		ulong local5 = 0
		ulong local6 = 0
		System.Int64 local7 = 208
		ulong local8 = 0
		System.Int64 local9 = 0x9D0
		ulong local10 = 0
		ulong local11 = 0
		System.Int64 local12 = 0x978
		ulong local13 = 0
		ulong local14 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator label)
		ProjectM.CollisionSystem local15 = this._CollisionSystem
		ulong local16 = 0

		Unity.Physics.CollisionWorld local17 = local15.GetCollisionWorldAndComplete()
		Unity.Physics.Broadphase local18 = local17.Broadphase
		  = local17.
		  = local17.
		  = local17.
		  = local17.
		  = local17.
		  = local17.
		Unity.Physics.Broadphase local19 = local17.Broadphase
		  = local17.
		  = local17.
		  = local17.
		  = local17.
		  = local17.
		System.Int64 local20 = 1

		Unity.Entities.BufferFromEntity`1<ProjectM.AbilityGroupSlotBuffer> local21 = .GetBufferFromEntity<ProjectM.AbilityGroupSlotBuffer>()
		  = local21.
		ulong local24 = 0

		Unity.Entities.BufferFromEntity`1<ProjectM.PrefabGUIDModificationBuffer> local25 = .GetBufferFromEntity<ProjectM.PrefabGUIDModificationBuffer>()
		  = local25.
		ulong local28 = 0

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityGroupSlot> local29 = .GetComponentDataFromEntity<ProjectM.AbilityGroupSlot>()
		Unity.Entities.LookupCache local31 = local29.m_Cache
		ulong local32 = 0

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription local33 = base.Entities
		ulong local34 = 0
		System.Int64 local35 = 208
		ulong local36 = 0

		.ScheduleTimeInitialize(this, local13) //(ReplaceAbilityOnSlotSystem componentSystem, <>c__DisplayClass10_0& displayClass)
		ulong local37 = 0

		base.CompleteDependency()
		Unity.Entities.EntityQuery local38 = this.<>Spawn_entityQuery
		ulong local39 = 0

		System.Boolean local40 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (local40 != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate local41 = ProjectM.ReplaceAbilityOnSlotSystem/ProjectM.<>c__DisplayClass_Spawn.s_RunWithoutJobSystemDelegateFieldNoBurst
		ulong local42 = 0
		Unity.Profiling.ProfilerMarker local43 = this.<>Spawn_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.ReplaceAbilityOnSlotSystem/ProjectM.<>c__DisplayClass_Spawn>()
		System.Int64 local45 = 1
		ulong local46 = 0

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant43 != 0)
            goto INSN_182491875
        endif

		if (local45 == 0)
            goto INSN_1824913E4
        endif
		System.UInt32 local47 = local45 - 1

		INSN_1824913E4:
		ulong local48 = 0

		.WriteToDisplayClass(local13) //(<>c__DisplayClass10_0& displayClass)
		ulong local49 = 0

		Unity.Entities.EntityManager local50 = .EntityManager
		ulong local51 = 0

		[instruction error - managed method being called is null]
		ulong local52 = 0

		.Dispose()
		ulong local53 = 0
		ulong local54 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator label)
		ulong local55 = 0

		ProjectM.ModificationStructure local56 = .GetModificationStruct()
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> local58 = local56.ModificationReferences
		ulong local59 = 0

		Unity.Entities.BufferFromEntity`1<ProjectM.PrefabGUIDModificationBuffer> local60 = .GetBufferFromEntity<ProjectM.PrefabGUIDModificationBuffer>()
		  = local60.
		ulong local62 = 0

		Unity.Entities.BufferFromEntity`1<ProjectM.BoolModificationBuffer> local63 = .GetBufferFromEntity<ProjectM.BoolModificationBuffer>()
		  = local63.
		ulong local65 = 0

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityGroupSlot> local66 = .GetComponentDataFromEntity<ProjectM.AbilityGroupSlot>()
		Unity.Entities.LookupCache local68 = local66.m_Cache
		System.Int64 local69 = 1

		Unity.Entities.BufferFromEntity`1<ProjectM.AbilityGroupSlotBuffer> local70 = .GetBufferFromEntity<ProjectM.AbilityGroupSlotBuffer>()
		  = local70.



	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceAbilityOnSlotSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceAbilityOnSlotSystem
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.ReplaceAbilityOnSlotSystem.<>GetEntityQuery_ForSpawn_From()
		this.<>Spawn_entityQuery = constant11
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local6 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local6, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ReplaceAbilityOnSlotSystem/ProjectM.<>c__DisplayClass_Spawn.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.ReplaceAbilityOnSlotSystem/ProjectM.<>c__DisplayClass_Spawn.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.ReplaceAbilityOnSlotSystem/ProjectM.<>c__DisplayClass_Spawn.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local10 = 0
		ulong local11 = 0
		System.Int32 constant21 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("Spawn", {'constant21' (constant value of type System.UInt16)}, local10, local11) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>Spawn_profilerMarker = intPtr
		System.Int64 local13 = 1
		Unity.Entities.EntityQueryDesc[] local14 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local14[0] = entityQueryDesc
		System.Int64 local17 = 1
		Unity.Entities.ComponentType[] local18 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.AbilityGroupSlotModificationBuffer>()
		local18[0] = componentType
		entityQueryDesc.All = local18
		System.Int64 local20 = 1
		Unity.Entities.ComponentType[] local21 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.ReplaceAbilityOnSlotSystem/Initialized>()
		local21[0] = componentType2
		entityQueryDesc.None = local21

		[instruction error - managed method being called is null]
		this.<>Update_entityQuery = constant46
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local26 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local26, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ReplaceAbilityOnSlotSystem/ProjectM.<>c__DisplayClass_Update.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.ReplaceAbilityOnSlotSystem/ProjectM.<>c__DisplayClass_Update.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.ReplaceAbilityOnSlotSystem/ProjectM.<>c__DisplayClass_Update.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		ulong local30 = 0
		ulong local31 = 0
		System.Int32 constant56 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("Update", {'constant56' (constant value of type System.UInt16)}, local30, local31) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>Update_profilerMarker = intPtr2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceAbilityOnSlotSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForSpawn_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityOwner>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ReplaceAbilityOnSlotData>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ReplaceAbilityOnSlotBuff>()
		local4[3] = componentType4
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local9 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadWrite<ProjectM.ReplaceAbilityOnSlotSystem/Initialized>()
		local9[0] = componentType5
		entityQueryDesc.None = local9

		[instruction error - managed method being called is null]
		componentSystem. = constant41
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceAbilityOnSlotSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForUpdate_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.AbilityGroupSlotModificationBuffer>()
		local4[0] = componentType
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local6 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.ReplaceAbilityOnSlotSystem/Initialized>()
		local6[0] = componentType2
		entityQueryDesc.None = local6

		[instruction error - managed method being called is null]
		componentSystem. = constant32
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceAbilityOnSlotSystem
	static System.Void Initialize$<>c__DisplayClass_Spawn_RunWithoutJobSystem_00000496$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceAbilityOnSlotSystem
	static System.Void Initialize$<>c__DisplayClass_Update_RunWithoutJobSystem_0000049F$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


