Type: EvaluateCastOptionsSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EvaluateCastOptionsSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.CollisionDetectionSystem_Server existingSystem2 = world2.GetExistingSystem<ProjectM.CollisionDetectionSystem_Server>()
		this._CollisionDetectionSystem = existingSystem2

		Unity.Entities.World world3 = base.World

		ProjectM.CollisionSystem existingSystem3 = world3.GetExistingSystem<ProjectM.CollisionSystem>()
		this._CollisionSystem = existingSystem3

		Unity.Entities.World world4 = base.World

		ProjectM.PostUpdateBarrier existingSystem4 = world4.GetExistingSystem<ProjectM.PostUpdateBarrier>()
		this._PostUpdateBarrier = existingSystem4

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._ServerDebugSettings = constant27

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor2 = SingletonAccessor`1.Create()
		this._BalanceSettings = constant30

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor3 = SingletonAccessor`1.Create()
		this._DayNightCycle = constant33

		Unity.Entities.EntityManager entityManager4 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor4 = SingletonAccessor`1.Create()
		this._ServerTime = constant36

		Unity.Entities.EntityManager entityManager5 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor5 = SingletonAccessor`1.Create()
		this._WorldFrame = constant39

		Unity.Entities.World world5 = base.World

		ProjectM.Terrain.TerrainManager existingSystem5 = world5.GetExistingSystem<ProjectM.Terrain.TerrainManager>()
		this._TerrainManager = existingSystem5
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EvaluateCastOptionsSystem
	System.Void OnDestroy()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EvaluateCastOptionsSystem
	System.Void OnUpdate()
		ulong local5 = 0
		ulong local8 = 0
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

		ProjectM.WorldFrame singleton = .GetSingleton()
		System.Int32 4 = 4
		System.Int32 3 = 3

		..ctor(4, 3) //(Int32 initialCapacity, Allocator allocator)

		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkLineOfSight> bufferFromEntity = .GetBufferFromEntity<ProjectM.Terrain.ChunkLineOfSight>()
		  = bufferFromEntity.

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Health> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Health>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		SingletonAccessor`1<ProjectM.ServerTime> _ServerTime = this._ServerTime
		SingletonAccessor`1<ProjectM.DayNightCycle> _DayNightCycle = this._DayNightCycle
		SingletonAccessor`1<ProjectM.ServerGameBalanceSettings> _BalanceSettings = this._BalanceSettings
		SingletonAccessor`1<ProjectM.SyncedServerDebugSettings> _ServerDebugSettings = this._ServerDebugSettings

		ProjectM.GameplayConditionChecker gameplayConditionChecker = ProjectM.GameplayConditionChecker.Create()
		ProjectM.Terrain.TerrainManager _TerrainManager = this._TerrainManager

		ProjectM.Terrain.TerrainChunkLookup chunksAndComplete = .GetChunksAndComplete()
		ProjectM.CollisionDetectionSystem_Server _CollisionDetectionSystem = this._CollisionDetectionSystem

		ProjectM.CollisionDetection collisionDetectionAndComplete = .GetCollisionDetectionAndComplete()
		ulong local48 = 0

		Unity.Mathematics.Random random = ProjectM.RandomHelper.Create()
		SingletonAccessor`1<ProjectM.ServerTime> _ServerTime2 = this._ServerTime

		System.Double serverTime = ProjectM.AiUtility.GetServerTime(_ServerTime2) //(SingletonAccessor`1 accessor)

		Unity.Core.TimeData time = base.Time
		System.Single deltaTime = time.DeltaTime
		ProjectM.PostUpdateBarrier _PostUpdateBarrier = this._PostUpdateBarrier

		[instruction error - managed method being called is null]

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>Cleanup_entityQuery = this.<>Cleanup_entityQuery
		ulong local66 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Behaviours.EvaluateCastOptionsSystem/ProjectM.Behaviours.<>c__DisplayClass_Cleanup.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>Cleanup_profilerMarker = this.<>Cleanup_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Behaviours.EvaluateCastOptionsSystem/ProjectM.Behaviours.<>c__DisplayClass_Cleanup>(local5, <>Cleanup_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		System.Int64 local72 = 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local5) //(IntPtr markerPtr)

		if (constant71 != 0)
            goto INSN_18283DBCB
        endif

		if (local72 == 0)
            goto INSN_18283DA73
        endif
		System.UInt32 local74 = local72 - 1

		INSN_18283DA73:

		.WriteToDisplayClass()

		[instruction error - managed method being called is null]

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local79 = 0

		System.Boolean jobCompilerEnabled2 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled2 == False)
            goto INSN_18283DADE
        endif
		 += 8

		INSN_18283DADE:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.Behaviours.EvaluateCastOptionsSystem/ProjectM.Behaviours.<>c__DisplayClass_Evaluation.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Behaviours.EvaluateCastOptionsSystem/ProjectM.Behaviours.<>c__DisplayClass_Evaluation>()
		local74 += 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant86 != 0)
            goto INSN_18283DBD5
        endif

		if (local74 == 0)
            goto INSN_18283DB69
        endif
		System.UInt32 local85 = local74 - 1
		local74 = local85
		if ( == 696) local74 = local85

		INSN_18283DB69:

		.WriteToDisplayClass()

		.Dispose()

		if (constant92 != 0)
            goto INSN_18283DBEF
        endif
		return

		INSN_18283DBCB:

		INSN_18283DBD5:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_18283DBEF:



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EvaluateCastOptionsSystem
	static Unity.Entities.Entity FindStateEntity(Unity.Entities.EntityManager entityManager, ProjectM.Behaviours.EvaluateCastOptionsRequest& request, ProjectM.Behaviours.EvaluateCastOptionsSystem/JobParams& jobParams)
		  = request.
		ulong local3 = 0

		System.Boolean boolean = .HasComponent<ProjectM.Behaviours.CastOptionStateBuffer>()

		if (boolean != False)

		    ProjectM.Behaviours.BehaviourTreeState componentData = .GetComponentData<ProjectM.Behaviours.BehaviourTreeState>()
		    ProjectM.Behaviours.GenericEnemyState local6 = componentData.Value

		    Unity.Entities.DynamicBuffer`1<ProjectM.Behaviours.CastOptionStateBuffer> buffer = .GetBuffer<ProjectM.Behaviours.CastOptionStateBuffer>()
		    ulong local8 = 0

		    System.Int32 length = .Length

		    if (length > 0)

		        T item = .Item
		          = .

		        if (local6 == )
                    goto INSN_18283C81C
                endif
		        local8 += 1

		        System.Int32 length2 = .Length
		    endif
            
		    ulong local13 = 0

		    [instruction error - managed method being called is null]
		    return boolean

		    INSN_18283C81C:

		    ProjectM.Behaviours.CastOptionStateBuffer item2 = .Item
		    System.Int32 version = item2.Entity.Version
		    return constant31



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EvaluateCastOptionsSystem
	static System.Void FindCandidate(Unity.Entities.EntityManager entityManager, ProjectM.Behaviours.EvaluateCastOptionsRequest& request, ProjectM.Behaviours.EvaluateCastOptionsSystem/JobParams& jobParams)
		ulong local3 = 0

		Unity.Entities.Entity entity = ProjectM.Behaviours.EvaluateCastOptionsSystem.FindStateEntity()
		ulong local6 = 0

		[instruction error - managed method being called is null]

		System.Boolean boolean = Unity.Entities.Entity.op_Equality(entity, entity) //(Entity lhs, Entity rhs)

		if (boolean == False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.Behaviours.CastOptionGroupBuffer> buffer = .GetBuffer<ProjectM.Behaviours.CastOptionGroupBuffer>()
		    ulong local10 = 0

		    System.Int32 length = .Length

		    if (length > 0)

		        ProjectM.Behaviours.CastOptionGroupBuffer item = .Item

		        System.Boolean boolean2 = ProjectM.Behaviours.EvaluateCastOptionsSystem.EvaluateGroup()

		        if (boolean2 == False)
		            local10 += 1

		            System.Int32 length2 = .Length
		        endif
                
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EvaluateCastOptionsSystem
	static System.Boolean EvaluateGroup(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity stateEntity, Unity.Entities.Entity groupEntity, ProjectM.Behaviours.EvaluateCastOptionsRequest& request, ProjectM.Behaviours.EvaluateCastOptionsSystem/JobParams& jobParams)
		ulong local5 = 0

		Unity.Entities.DynamicBuffer`1<ProjectM.Behaviours.CastOptionBuffer> buffer = .GetBuffer<ProjectM.Behaviours.CastOptionBuffer>(stateEntity) //(Entity entity)
		ulong local7 = 0
		System.Int32 2 = 2

		..ctor(2) //(Allocator allocator)

		System.Int32 length = .Length

		if (length > 0)

		    System.Int32 item = .Item
		      = item.
		      = item.
		      = item.

		    if (constant22 > 0)
		        local7 += constant22

		        .Add()
		    endif
            
		     += 1

		    System.Int32 length2 = .Length
		endif
        

		System.Int32 length3 = .Length

		if (length3 <= 0)
            goto INSN_18283BC77
        endif
		ulong local13 = 0

		System.Int32 length4 = .Length

		System.Int32 item2 = .Item

		T item3 = .Item
		  = .
		  = .
		  = .
		local13 += constant38

		System.Boolean boolean = ProjectM.Behaviours.EvaluateCastOptionsSystem.Evaluate()

		if (boolean != False)
            goto INSN_18283BCA6
        endif

		.RemoveAtSwapBack(length4) //(Int32 index)
		local7 -= local17

		System.Int32 length5 = .Length

		INSN_18283BC77:
		ulong local22 = 0
		return local22

		INSN_18283BCA6:
		. = 0
		. = 1

		if (length5 != 0)
            goto INSN_18283BD63
        endif

		if (length5 != 0)
            goto INSN_18283BD3D
        endif

		INSN_18283BD3D:
		System.Int64 local26 = 1

		if (local26 != 0)
            goto INSN_18283BD63
        endif

		ProjectM.Behaviours.EvaluateCastOptionsSystem.Finish()

		INSN_18283BD63:



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EvaluateCastOptionsSystem
	static System.Void SuccessDelay(Unity.Entities.EntityManager entityManager, ProjectM.Behaviours.EvaluateCastOptionsRequest& request, ProjectM.Behaviours.EvaluateCastOptionsSystem/JobParams& jobParams)
		ulong local3 = 0

		Unity.Entities.Entity entity = ProjectM.Behaviours.EvaluateCastOptionsSystem.FindStateEntity()
		ulong local6 = 0

		[instruction error - managed method being called is null]

		System.Boolean boolean = Unity.Entities.Entity.op_Equality(entity, entity) //(Entity lhs, Entity rhs)

		if (boolean == False)
		    Unity.Entities.Entity candidateEntity = request.InternalState.CandidateEntity

		    System.Boolean boolean2 = entity.HasComponent<Unity.Transforms.Translation>(candidateEntity) //(Entity entity)
		    ulong local11 = 0

		    if (boolean2 != False)

		        Unity.Entities.DynamicBuffer`1<ProjectM.Behaviours.CastOptionGroupBuffer> buffer = .GetBuffer<ProjectM.Behaviours.CastOptionGroupBuffer>(candidateEntity) //(Entity entity)

		        System.Int32 length = .Length

		        if (length > 0)

		            ProjectM.Behaviours.CastOptionGroupBuffer item = .Item

		            [instruction error - managed method being called is null]

		            if (item == 0)

		                System.Boolean boolean3 = ProjectM.Behaviours.EvaluateCastOptionsSystem.EvaluateGroup()

		                if (boolean3 != False)
                            goto INSN_18283DF3C
                        endif
		                local11 += 1

		                System.Int32 length2 = .Length
		            endif
                    
		            ulong local21 = 0

		            Unity.Entities.DynamicBuffer`1<ProjectM.Behaviours.CastOptionBuffer> buffer2 = .GetBuffer<ProjectM.Behaviours.CastOptionBuffer>()

		            T item2 = .Item
		              = .
		              = .
		              = .
		            System.Single deltaTime = jobParams.DeltaTime
		            request.InternalState.CurrentSuccessDelayElapsed = deltaTime

		            if (deltaTime >= )
                        goto INSN_18283DF62
                    endif

		            Unity.Transforms.Translation componentData = .GetComponentData<Unity.Transforms.Translation>()
		              = componentData.

		            Unity.Transforms.Translation componentData2 = .GetComponentData<Unity.Transforms.Translation>()
		            Unity.Entities.Entity candidateEntity2 = request.InternalState.CandidateEntity
		              = componentData2.

		            if ( > deltaTime)
                        goto INSN_18283DF38
                    endif

		            System.Boolean boolean4 = ProjectM.Behaviours.EvaluateCastOptionsSystem.EvaluateCandidate()

		            if (boolean4 != False)
                        goto INSN_18283DF3C
                    endif
		        endif
                
		        request.Status = local11

		        INSN_18283DF3C:
		    endif
            
		    return

		    INSN_18283DF62:

		    ProjectM.Behaviours.EvaluateCastOptionsSystem.Finish()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EvaluateCastOptionsSystem
	static System.Single GetCooldown(ProjectM.Behaviours.CastOptionBuffer& castOption, ProjectM.Behaviours.EvaluateCastOptionsSystem/JobParams& jobParams)
		ProjectM.Behaviours.CastOptionCooldown cooldown = castOption.Cooldown
		ulong local3 = 0
		Unity.Mathematics.Random random = jobParams.Random
		System.UInt32 local5 = random.state
		System.Single single = castOption.Cooldown.Max
		jobParams.Random = local5
		return random
		return single



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EvaluateCastOptionsSystem
	static System.Void Finish(Unity.Entities.EntityManager entityManager, ProjectM.Behaviours.CastOptionBuffer& castOption, ProjectM.Behaviours.EvaluateCastOptionsRequest& request, ProjectM.Behaviours.EvaluateCastOptionsSystem/JobParams& jobParams)
		ulong local4 = 0

		System.Boolean boolean = ProjectM.Behaviours.AiAbilityHelpers.TryGetCurrentAbilityStateEntity()

		if (boolean != False)
		    ulong local6 = 0
		    request.Response = constant10
		    System.Boolean interruptOnTargetDeath = castOption.InterruptOnTargetDeath
		    request.Response.InterruptOnTargetDeath = interruptOnTargetDeath
		    Unity.Entities.Entity candidateEntity = request.InternalState.CandidateEntity
		    request.Response.TargetEntity = candidateEntity
		    Unity.Mathematics.Random random = jobParams.Random
		    System.UInt32 local10 = random.state
		    ProjectM.Behaviours.CastOptionCooldown cooldown = castOption.Cooldown
		    System.Single single = castOption.Cooldown.Max
		    jobParams.Random = local10
		    request.Response.Cooldown = single
		    ProjectM.Behaviours.CastOptionIgnoreCooldown ignoreCooldown = castOption.IgnoreCooldown

		    if (ignoreCooldown != 1)

		        ProjectM.Behaviours.AiAbilityHelpers.SetAbilityCooldown()
		    endif
            

		    if (ignoreCooldown == 2)
                goto INSN_18283CAAA
            endif

		    ProjectM.AbilityBar_Shared componentData = .GetComponentData<ProjectM.AbilityBar_Shared>()

		    .SetComponentData<ProjectM.AbilityBar_Shared>()

		    INSN_18283CAAA:
		    request.Status = 2
		    System.Int32 frame = jobParams.Frame
		    request.SuccessFrame = frame
		else
		    request.Status = local4
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EvaluateCastOptionsSystem
	static ProjectM.Behaviours.CastOptionBuffer GetCastOption(Unity.Entities.EntityManager entityManager, ProjectM.Behaviours.EvaluateCastOptionsRequest& request, ProjectM.Behaviours.EvaluateCastOptionsSystem/JobParams& jobParams)
		  = jobParams.
		ulong local3 = 0

		Unity.Entities.DynamicBuffer`1<ProjectM.Behaviours.CastOptionBuffer> buffer = .GetBuffer<ProjectM.Behaviours.CastOptionBuffer>()
		  = jobParams.

		T item = .Item
		  = .
		entityManager.m_EntityDataAccess = constant12
		  = .
		entityManager. = 
		  = .
		entityManager. = constant12
		entityManager. = 
		return entityManager



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EvaluateCastOptionsSystem
	static Unity.Collections.NativeList`1<ProjectM.CastResult> GetCandidates(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity, System.Single range, ProjectM.Behaviours.EvaluateCastOptionsSystem/JobParams& jobParams)

		Unity.Transforms.Translation componentData = .GetComponentData<Unity.Transforms.Translation>()
		 += 2304
		  = componentData.

		Unity.Collections.NativeList`1<ProjectM.CastResult> nativeList = .OverlappingCircle()
		entityManager.m_EntityDataAccess = constant12
		return entityManager



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EvaluateCastOptionsSystem
	static System.Boolean Evaluate(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity conditionContainer, ProjectM.Behaviours.CastOptionBuffer& castOption, ProjectM.Behaviours.EvaluateCastOptionsRequest& request, ProjectM.Behaviours.EvaluateCastOptionsSystem/JobParams& jobParams, Unity.Entities.Entity& targetEntity)
		ulong local6 = 0
		ulong local7 = 0

		if (castOption.IgnoreCooldown == 1)

		    System.Boolean isAbilityOnCooldown = ProjectM.Behaviours.AiAbilityHelpers.IsAbilityOnCooldown()

		    if (isAbilityOnCooldown != False)
		        ulong local9 = 0

		        [instruction error - managed method being called is null]
		        local9.m_value = isAbilityOnCooldown
		    else

		        ProjectM.AbilityBar_Shared componentData = .GetComponentData<ProjectM.AbilityBar_Shared>(conditionContainer) //(Entity entity)

		        if (castOption.IgnoreCooldown == 2)
		            System.Single _Value = componentData.WeaponCooldownModifier._Value
		            ulong local21 = 0

		            if (_Value > local21)
                        goto INSN_18283C579
                    endif
		        endif
                

		        Unity.Transforms.Translation componentData2 = .GetComponentData<Unity.Transforms.Translation>(conditionContainer) //(Entity entity)
		          = componentData2.

		        Unity.Collections.NativeList`1<ProjectM.CastResult> nativeList = .OverlappingCircle()

		        System.Int32 length = .Length

		        T item = .Item

		        T item2 = .Item
		          = .
		          = .
		          = .
		          = .

		        System.Boolean boolean = ProjectM.Behaviours.EvaluateCastOptionsSystem.EvaluateCandidate()

		        if (boolean != False)
                    goto INSN_18283C51E
                endif

		        .RemoveAtSwapBack(length) //(Int32 index)

		        INSN_18283C51E:

		        System.Int32 length2 = .Length

		        if (length2 == 0)
                    goto INSN_18283C579
                endif

		        Unity.Entities.Entity entity = ProjectM.Behaviours.EvaluateCastOptionsSystem.BreakTie()
		        System.Int64 local34 = 1

		        INSN_18283C579:
		        ulong local35 = 0
		        local34.m_value = local35
		    endif
            
		    ulong local36 = 0
		    return local36



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EvaluateCastOptionsSystem
	static Unity.Entities.Entity BreakTie(Unity.Entities.EntityManager entityManager, ProjectM.Behaviours.CastOptionBuffer& castOption, Unity.Collections.NativeList`1<ProjectM.CastResult> candidates, ProjectM.Behaviours.EvaluateCastOptionsSystem/JobParams& jobParams)

		if ( != 2)
		    ProjectM.Behaviours.CastOptionTieBreaker tieBreaker = castOption.TieBreaker

		    if (tieBreaker != 0)

		        if (tieBreaker != 0)

		            if (tieBreaker != 1)

		                UnityEngine.Debug.LogError("Unknown CastOptionTieBreakerSource Source supplied!") //(Object message)
		            else

		                tieBreaker.Sort()
		            else

		                .Sort(candidates) //(NativeList`1& candidates)
		            else

		                tieBreaker.Sort()
		            endif
                    

		            if ( == 0)
                        goto INSN_18283B710
                    endif

		            System.Int32 length = candidates.Length
		            System.Int32 local15 = length - 1

		            INSN_18283B710:
		        else

		            System.Int32 length2 = candidates.Length
		            Unity.Mathematics.Random random = jobParams.Random
		            System.UInt32 local19 = random.state
		            Unity.Mathematics.Random local20 = random * length2
		            jobParams.Random = local19
		        endif
                

		        T item = local19.Item
		        return item



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EvaluateCastOptionsSystem
	static System.Boolean EvaluateCandidate(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity conditionContainer, ProjectM.Behaviours.CastOptionBuffer& castOption, ProjectM.Behaviours.EvaluateCastOptionsSystem/Candidate candidate, ProjectM.Behaviours.EvaluateCastOptionsRequest& request, ProjectM.Behaviours.EvaluateCastOptionsSystem/JobParams& jobParams)
		ulong local7 = 0

		System.Boolean boolean = ProjectM.Behaviours.EvaluateCastOptionsSystem.EvaluateHardCodedConditions()

		if (boolean != False)
		    System.Int32 groupConditionIndex = castOption.GroupConditionIndex

		    System.Boolean boolean2 = .CheckConditionGroup()

		    if (boolean2 != False)
		        System.Int32 conditionIndex = castOption.ConditionIndex

		        System.Boolean boolean3 = .CheckConditionGroup()

		        if (boolean3 != False)

		            if (castOption.IgnoreLineOfSight != local7)
		            else

		                Unity.Transforms.Translation componentData = .GetComponentData<Unity.Transforms.Translation>(conditionContainer) //(Entity entity)
		                  = componentData.

		                Unity.Transforms.Translation componentData2 = .GetComponentData<Unity.Transforms.Translation>(conditionContainer) //(Entity entity)
		                  = componentData2.

		                System.Boolean boolean4 = ProjectM.LineOfSightUtility.AiLineOfSight()
		            else
		                ulong local19 = 0
		            endif
                    
		            return local19



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EvaluateCastOptionsSystem
	static System.Boolean EvaluateHardCodedConditions(Unity.Entities.EntityManager entityManager, ProjectM.Behaviours.EvaluateCastOptionsRequest& request, ProjectM.Behaviours.CastOptionBuffer& castOption, ProjectM.Behaviours.EvaluateCastOptionsSystem/Candidate candidate, ProjectM.Behaviours.EvaluateCastOptionsSystem/JobParams& jobParams)
		System.Single distanceSquared = candidate.DistanceSquared
		ProjectM.Behaviours.CastOptionRange range = castOption.Range

		if (range <= )
		    ProjectM.Behaviours.CastOptionAggroFilter aggroFilter = castOption.AggroFilter

		    if (aggroFilter == 1)
                goto INSN_18283BE7B
            endif

		    if (aggroFilter != 0)
                goto INSN_18283BEC1
            endif

		    Unity.Entities.DynamicBuffer`1<ProjectM.AggroBuffer> buffer = .GetBuffer<ProjectM.AggroBuffer>()
		    System.Single distanceSquared2 = candidate.DistanceSquared

		    System.Boolean boolean = ProjectM.AggroUtility.ContainsExcludeNonAggroable()

		    if (boolean != False)
                goto INSN_18283BEC1
            endif
		endif
        
		ulong local13 = 0
		return local13

		INSN_18283BE7B:

		ProjectM.AggroConsumer componentData = .GetComponentData<ProjectM.AggroConsumer>()

		[instruction error - managed method being called is null]

		if (componentData == 0)

		    INSN_18283BEC1:

		    System.Boolean boolean2 = .HasComponent<ProjectM.Stealthable>()

		    if (boolean2 == False)
                goto INSN_18283BF31
            endif

		    ProjectM.Stealthable componentData2 = .GetComponentData<ProjectM.Stealthable>()
		    ProjectM.ModifiableBool modelInvisible = componentData2.ModelInvisible

		    if (modelInvisible == 0)

		        INSN_18283BF31:

		        if (castOption.AngleRequirement != 0)

		            Unity.Transforms.Translation componentData3 = .GetComponentData<Unity.Transforms.Translation>()
		              = componentData3.

		            Unity.Transforms.Translation componentData4 = .GetComponentData<Unity.Transforms.Translation>()
		              = componentData4.

		            Unity.Transforms.Rotation componentData5 = .GetComponentData<Unity.Transforms.Rotation>()

		            Unity.Mathematics.float3 float3 = Unity.Mathematics.math.forward()
		            System.Single single = float3.z

		            [instruction error - managed method being called is null]

		            [instruction error - managed method being called is null]

		            System.Single single2 = UnityEngine.Vector2.SignedAngle()
		            ProjectM.Behaviours.CastOptionAngleRequirement angleRequirement = castOption.AngleRequirement

		            if (angleRequirement == 1)
		            else

		                if (angleRequirement == 2)
		                else

		                    if (angleRequirement == 3)
		                    else

		                        if (angleRequirement == 4)
		                        else

		                            if (angleRequirement == 5)
		                            else

		                                if (angleRequirement == 6)
		                                else

		                                    if (angleRequirement == 7)
		                                        ulong local32 = 0

		                                        if (single2 <= local32)
		                                        else

		                                            if (angleRequirement == 8)
		                                                ulong local33 = 0

		                                                if (local33 <= single2)
		                                                else

		                                                    if (angleRequirement == 9)

		                                                        if (single2 <= -45)
		                                                        else

		                                                            if (angleRequirement == 10)
		                                                            endif
                                                                    

		                                                            if (single2 <= 135)
		                                                            endif
                                                                    



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EvaluateCastOptionsSystem
	static System.Boolean IsAbilityOnCooldown(Unity.Entities.EntityManager entityManager, System.Int32 abilityIndex, ProjectM.Behaviours.EvaluateCastOptionsRequest& request, ProjectM.Behaviours.EvaluateCastOptionsSystem/JobParams& jobParams)

		System.Boolean isAbilityOnCooldown = ProjectM.Behaviours.AiAbilityHelpers.IsAbilityOnCooldown()
		return isAbilityOnCooldown



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EvaluateCastOptionsSystem
	static System.Boolean TryGetCurrentAbilityStateEntity(Unity.Entities.EntityManager entityManager, System.Int32 abilityIndex, ProjectM.Behaviours.EvaluateCastOptionsRequest& request, ProjectM.Behaviours.EvaluateCastOptionsSystem/JobParams& jobParams, Unity.Entities.Entity& result)

		System.Boolean boolean = ProjectM.Behaviours.AiAbilityHelpers.TryGetCurrentAbilityStateEntity()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EvaluateCastOptionsSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EvaluateCastOptionsSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 1
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Behaviours.EvaluateCastOptionsRequest>()
		local7[0] = componentType
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>Cleanup_entityQuery = constant29
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local12 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local12, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Behaviours.EvaluateCastOptionsSystem/ProjectM.Behaviours.<>c__DisplayClass_Cleanup.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Behaviours.EvaluateCastOptionsSystem/ProjectM.Behaviours.<>c__DisplayClass_Cleanup.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Behaviours.EvaluateCastOptionsSystem/ProjectM.Behaviours.<>c__DisplayClass_Cleanup.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local16 = 0
		ulong local17 = 0
		System.Int32 constant39 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("Cleanup", {'constant39' (constant value of type System.UInt16)}, local16, local17) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>Cleanup_profilerMarker = intPtr
		System.Int64 local19 = 1
		Unity.Entities.EntityQueryDesc[] local20 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local20[0] = entityQueryDesc2
		System.Int64 local23 = 1
		Unity.Entities.ComponentType[] local24 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Behaviours.EvaluateCastOptionsRequest>()
		local24[0] = componentType2
		entityQueryDesc2.All = local24

		[instruction error - managed method being called is null]
		this.<>Evaluation_entityQuery = constant58
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local29 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local29, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Behaviours.EvaluateCastOptionsSystem/ProjectM.Behaviours.<>c__DisplayClass_Evaluation.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.Behaviours.EvaluateCastOptionsSystem/ProjectM.Behaviours.<>c__DisplayClass_Evaluation.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Behaviours.EvaluateCastOptionsSystem/ProjectM.Behaviours.<>c__DisplayClass_Evaluation.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		ulong local33 = 0
		ulong local34 = 0
		System.Int32 constant68 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("Evaluation", {'constant68' (constant value of type System.UInt16)}, local33, local34) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>Evaluation_profilerMarker = intPtr2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EvaluateCastOptionsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForCleanup_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Behaviours.EvaluateCastOptionsRequest>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EvaluateCastOptionsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForEvaluation_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Behaviours.EvaluateCastOptionsRequest>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EvaluateCastOptionsSystem
	static System.Void Initialize$<>c__DisplayClass_Cleanup_RunWithoutJobSystem_000005CA$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EvaluateCastOptionsSystem
	static System.Void Initialize$<>c__DisplayClass_Evaluation_RunWithoutJobSystem_000005D3$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


