Type: BuffSequenceSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.BuffSequenceSystem
	System.Void OnCreate()
		ulong local1 = 0

		..ctor("Entity") //(String source)
		ulong local3 = 0
		this._InputEntity = local1
		this. = local1
		this._InputEntity.bytes.offset0016.byte0014 = local1
		this._InputEntity.bytes.offset0032.byte0014 = local1

		..ctor("Owner") //(String source)
		this._InputOwner = local3
		this. = local1
		this._InputOwner.bytes.offset0016.byte0014 = local3
		this._InputOwner.bytes.offset0032.byte0014 = local1

		..ctor("Position") //(String source)
		this._InputPosition = local3
		this. = local1
		this._InputPosition.bytes.offset0016.byte0014 = local3
		this._InputPosition.bytes.offset0032.byte0014 = local1

		..ctor("Rotation") //(String source)
		this._InputRotation = local3
		this. = local1
		this._InputRotation.bytes.offset0016.byte0014 = local3
		this._InputRotation.bytes.offset0032.byte0014 = local1

		..ctor("Stacks") //(String source)
		this._InputStacks = local3
		this. = local1
		this._InputStacks.bytes.offset0016.byte0014 = local3
		this._InputStacks.bytes.offset0032.byte0014 = local1

		..ctor("Lifetime") //(String source)
		this._InputLifeTime = local3
		this. = local1
		this._InputLifeTime.bytes.offset0016.byte0014 = local3
		this._InputLifeTime.bytes.offset0032.byte0014 = local1

		..ctor("BuffTarget") //(String source)
		this._InputBuffTarget = local3
		this. = local1
		this._InputBuffTarget.bytes.offset0016.byte0014 = local3
		this._InputBuffTarget.bytes.offset0032.byte0014 = local1

		..ctor("EndPosition") //(String source)
		this._InputEndPosition = local3
		this. = local1
		this._InputEndPosition.bytes.offset0016.byte0014 = local3
		this._InputEndPosition.bytes.offset0032.byte0014 = local1

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = orCreateSystem

		Unity.Entities.World world2 = base.World

		ProjectM.CollisionSystem orCreateSystem2 = world2.GetOrCreateSystem<ProjectM.CollisionSystem>()
		this._CollisionSystem = orCreateSystem2

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._ServerDebugSettings = constant36

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor2 = SingletonAccessor`1.Create()
		this._BalanceSettings = constant39

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor3 = SingletonAccessor`1.Create()
		this._DayNightCycle = constant42

		Unity.Entities.EntityManager entityManager4 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor4 = SingletonAccessor`1.Create()
		this._ServerTime = constant45
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.BuffSequenceSystem
	System.Void OnDestroy()

		.Dispose()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.BuffSequenceSystem
	System.Void OnUpdate()
		ulong local5 = 0
		ulong local8 = 0

		Unity.Entities.ComponentDataFromEntity`1<Stunlock.Sequencer.SequenceInput> componentDataFromEntity = .GetComponentDataFromEntity<Stunlock.Sequencer.SequenceInput>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache

		Unity.Entities.BufferFromEntity`1<Stunlock.Sequencer.BlackboardElement> bufferFromEntity = .GetBufferFromEntity<Stunlock.Sequencer.BlackboardElement>()
		  = bufferFromEntity.

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity2 = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> componentDataFromEntity3 = .GetComponentDataFromEntity<Unity.Transforms.Rotation>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.LifeTime> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.LifeTime>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		Unity.Collections.FixedString64 _InputEntity = this._InputEntity
		  = this.
		System.Byte byte0014 = this._InputEntity.bytes.offset0016.byte0014
		System.Byte byte00142 = this._InputEntity.bytes.offset0032.byte0014
		Unity.Collections.FixedString64 _InputOwner = this._InputOwner
		  = this.
		System.Byte byte00143 = this._InputOwner.bytes.offset0016.byte0014
		System.Byte byte00144 = this._InputOwner.bytes.offset0032.byte0014
		Unity.Collections.FixedString64 _InputPosition = this._InputPosition
		  = this.
		System.Byte byte00145 = this._InputPosition.bytes.offset0016.byte0014
		System.Byte byte00146 = this._InputPosition.bytes.offset0032.byte0014
		Unity.Collections.FixedString64 _InputRotation = this._InputRotation
		  = this.
		System.Byte byte00147 = this._InputRotation.bytes.offset0016.byte0014
		System.Byte byte00148 = this._InputRotation.bytes.offset0032.byte0014
		Unity.Collections.FixedString64 _InputStacks = this._InputStacks
		  = this.
		System.Byte byte00149 = this._InputStacks.bytes.offset0016.byte0014
		System.Byte byte001410 = this._InputStacks.bytes.offset0032.byte0014
		Unity.Collections.FixedString64 _InputLifeTime = this._InputLifeTime
		  = this.
		System.Byte byte001411 = this._InputLifeTime.bytes.offset0016.byte0014
		System.Byte byte001412 = this._InputLifeTime.bytes.offset0032.byte0014
		Unity.Collections.FixedString64 _InputBuffTarget = this._InputBuffTarget
		  = this.
		System.Byte byte001413 = this._InputBuffTarget.bytes.offset0016.byte0014
		System.Byte byte001414 = this._InputBuffTarget.bytes.offset0032.byte0014
		Unity.Collections.FixedString64 _InputEndPosition = this._InputEndPosition
		  = this.
		System.Byte byte001415 = this._InputEndPosition.bytes.offset0016.byte0014
		System.Byte byte001416 = this._InputEndPosition.bytes.offset0032.byte0014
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
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap
		System.Int32 4 = 4
		System.Int32 3 = 3

		..ctor(4, 3) //(Int32 initialCapacity, Allocator allocator)
		SingletonAccessor`1<ProjectM.ServerTime> _ServerTime = this._ServerTime
		SingletonAccessor`1<ProjectM.DayNightCycle> _DayNightCycle = this._DayNightCycle
		SingletonAccessor`1<ProjectM.ServerGameBalanceSettings> _BalanceSettings = this._BalanceSettings
		SingletonAccessor`1<ProjectM.SyncedServerDebugSettings> _ServerDebugSettings = this._ServerDebugSettings

		ProjectM.GameplayConditionChecker gameplayConditionChecker = ProjectM.GameplayConditionChecker.Create()
		ulong local75 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator label)

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		ulong local82 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Sequencer.BuffSequenceSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Sequencer.BuffSequenceSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		System.Int64 local88 = 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant64 != 0)
            goto INSN_1847BE983
        endif

		if (local88 == 0)
            goto INSN_1847BE8C9
        endif
		System.UInt32 local90 = local88 - 1

		INSN_1847BE8C9:

		.WriteToDisplayClass()

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity5 = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache5 = componentDataFromEntity5.m_Cache

		Unity.Entities.EntityManager entityManager = .EntityManager

		[instruction error - managed method being called is null]

		.Dispose()

		.Dispose()

		if (constant75 != 0)
            goto INSN_1847BE98E
        endif
		return

		INSN_1847BE983:

		INSN_1847BE98E:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.BuffSequenceSystem
	static System.Boolean TryGetIndex(Unity.Entities.BlobArray`1<Stunlock.Sequencer.SequenceInputElement>& blackboardInput, Unity.Collections.FixedString64& inputName, System.Int32& index)
		ulong local3 = 0

		if ( > local3)

		    Stunlock.Sequencer.SequenceInputElement item = blackboardInput.Item

		    System.Boolean boolean = Unity.Collections.FixedString64.op_Equality()

		    if (boolean != False)
                goto INSN_1847BF5A7
            endif
		    local3 += 1
		endif
        
		ulong local7 = 0
		return local7

		INSN_1847BF5A7:

		Stunlock.Sequencer.SequenceInputElement item2 = blackboardInput.Item



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.BuffSequenceSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.BuffSequenceSystem
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.Sequencer.BuffSequenceSystem.<>GetEntityQuery_ForOnUpdate_LambdaJob0_From()
		this.<>OnUpdate_LambdaJob0_entityQuery = constant8
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local6 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local6, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Sequencer.BuffSequenceSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Sequencer.BuffSequenceSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Sequencer.BuffSequenceSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local10 = 0
		ulong local11 = 0
		System.Int32 constant18 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant18' (constant value of type System.UInt16)}, local10, local11) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.BuffSequenceSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Sequencer.BuffSequenceSpawned>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.BuffSequence>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityOwner>()
		local4[3] = componentType4
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant34
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.BuffSequenceSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00001C62$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


