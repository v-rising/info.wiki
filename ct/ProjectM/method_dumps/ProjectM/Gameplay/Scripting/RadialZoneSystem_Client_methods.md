Type: RadialZoneSystem_Client


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.RadialZoneSystem_Client
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Gameplay.Scripting.RadialZone_Sequence>()
		local1[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.LocalToWorld>()
		local1[1] = componentType2

		[instruction error - managed method being called is null]
		ulong local5 = 0
		this._RadialZoneEntitiesQuery = constant17
		System.Int32 4 = 4

		..ctor(4) //(Allocator allocator)
		this._ActiveSequences = local5

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.RadialZoneSystem_Client
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Transforms.LocalToWorld> nativeArray2 = .ToComponentDataArray<Unity.Transforms.LocalToWorld>()
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<ProjectM.Gameplay.Scripting.RadialZone_Sequence> nativeArray3 = .ToComponentDataArray<ProjectM.Gameplay.Scripting.RadialZone_Sequence>()
		ulong local14 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)
		ulong local15 = 0

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		.ScheduleTimeInitialize(this, local15) //(RadialZoneSystem_Client componentSystem, <>c__DisplayClass6_0& displayClass)

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		ulong local23 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Gameplay.Scripting.RadialZoneSystem_Client/ProjectM.Gameplay.Scripting.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Gameplay.Scripting.RadialZoneSystem_Client/ProjectM.Gameplay.Scripting.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		ulong local28 = 0

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant50 != 0)
            goto INSN_1828F880C
        endif

		.WriteToDisplayClass(local15) //(<>c__DisplayClass6_0& displayClass)

		System.Int32 length = .Length

		if (length <= 0)
            goto INSN_1828F851F
        endif

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1828F84AE
        endif

		T item = .Item
		  = .

		ProjectM.Gameplay.Scripting.RadialZoneSystem_Client/SequenceToPlayData item2 = .Item
		ProjectM.SequenceGUID local36 = item2.Guid

		[instruction error - managed method being called is null]

		if (item2 != 0)
            goto INSN_1828F8503
        endif
		local28 += 1

		System.Int32 length3 = .Length

		INSN_1828F84AE:
		ulong local38 = 0

		Unity.Entities.EntityManager entityManager = .EntityManager

		T item3 = .Item

		ProjectM.Shared.DestroyUtility.Destroy()

		entityManager.RemoveAtSwapBack(local28) //(Int32 index)

		INSN_1828F8503:
		local28 += 1

		System.Int32 length4 = entityManager.Length

		INSN_1828F851F:
		  = length4.

		System.Int32 length5 = .Length

		if (length5 <= 0)
            goto INSN_1828F8799
        endif

		System.Int32 length6 = .Length

		if (length6 <= 0)
            goto INSN_1828F860E
        endif

		T item4 = .Item
		  = .

		ProjectM.Gameplay.Scripting.RadialZoneSystem_Client/SequenceToPlayData item5 = .Item
		ProjectM.SequenceGUID local49 = item5.Guid
		Unity.Entities.EntityDataAccess* local50 = entityManager.m_EntityDataAccess

		[instruction error - managed method being called is null]

		if (item5 != 0)
            goto INSN_1828F85DC
        endif
		local28 += 1

		System.Int32 length7 = local50.Length

		INSN_1828F85DC:

		T item6 = .Item

		INSN_1828F860E:

		System.Boolean isEmpty = .IsEmpty

		if (isEmpty == False)
            goto INSN_1828F86D7
        endif

		ProjectM.Gameplay.Scripting.RadialZoneSystem_Client/SequenceToPlayData item7 = .Item

		[instruction error - managed method being called is null]
		ProjectM.SequenceGUID local58 = item7.Guid

		System.Boolean boolean = .TryGetValue(local58, local2) //(TKey key, TValue& item)

		if (boolean == False)
            goto INSN_1828F86D7
        endif

		Unity.Entities.EntityManager entityManager2 = .EntityManager

		ProjectM.SequenceState sequenceState = ProjectM.SequenceUtility.PlaySequence(entityManager2, local15, local2, local28) //(EntityManager entityManager, Entity targetEntity, Entity sequencePrefab, Entity secondaryTargetEntity)

		ProjectM.Gameplay.Scripting.RadialZoneSystem_Client/SequenceToPlayData item8 = .Item

		.Add()

		INSN_1828F86D7:

		Unity.Entities.EntityManager entityManager3 = .EntityManager

		Unity.Collections.FixedString64 fixedString64 = Unity.Collections.FixedString64.op_Implicit()
		  = fixedString64.
		System.Byte byte0014 = fixedString64.bytes.offset0016.byte0014
		System.Byte byte00142 = fixedString64.bytes.offset0032.byte0014

		ProjectM.Gameplay.Scripting.RadialZoneSystem_Client/SequenceToPlayData item9 = .Item

		ProjectM.SequenceStateExtensions.SetBlackboardInput<System.Single>()
		local28 += 1

		System.Int32 length8 = .Length

		INSN_1828F8799:
		throw new System.MissingMethodException()
		throw new System.MissingMethodException()
		throw new System.MissingMethodException()

		.Dispose()
		return
		throw new System.NullReferenceException()

		INSN_1828F880C:



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.RadialZoneSystem_Client
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.RadialZoneSystem_Client
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.RadialZoneSystem_Client
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 3
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalCharacter>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local7[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CanFly>()
		local7[2] = componentType3
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob0_entityQuery = constant32
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local14 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local14, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Gameplay.Scripting.RadialZoneSystem_Client/ProjectM.Gameplay.Scripting.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Gameplay.Scripting.RadialZoneSystem_Client/ProjectM.Gameplay.Scripting.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Gameplay.Scripting.RadialZoneSystem_Client/ProjectM.Gameplay.Scripting.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local18 = 0
		ulong local19 = 0
		System.Int32 constant42 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant42' (constant value of type System.UInt16)}, local18, local19) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.RadialZoneSystem_Client
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalCharacter>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CanFly>()
		local4[2] = componentType3
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.RadialZoneSystem_Client
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00002D83$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


