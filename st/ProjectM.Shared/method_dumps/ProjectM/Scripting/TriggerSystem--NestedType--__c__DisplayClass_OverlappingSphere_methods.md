Type: <>c__DisplayClass_OverlappingSphere


	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.TriggerSystem/ProjectM.Scripting.<>c__DisplayClass_OverlappingSphere
	System.Void OriginalLambdaBody(ProjectM.Scripting.Trigger& data, ProjectM.Scripting.Trigger_OverlappingSphere& overlappingSphere)
		Unity.Entities.Entity contextEntity = data.ContextEntity

		System.Boolean boolean = .HasComponent(contextEntity) //(Entity entity)

		if (boolean != False)
		    Unity.Entities.Entity contextEntity2 = data.ContextEntity

		    T item = .Item
		      = .
		    System.Single single = data.Offset.z

		    if (boolean == False)
		    else
		        System.Int64 local11 = 1
		    endif
            

		    if (boolean != False)
                goto INSN_1808CA325
            endif

		    INSN_1808CA325:
		    System.Int64 local13 = 1

		    if (boolean != False)
                goto INSN_1808CA338
            endif

		    INSN_1808CA338:
		    System.Int64 local15 = 1

		    if (local15 != 0)
                goto INSN_1808CA34A
            endif

		    if (local13 != 0)
                goto INSN_1808CA34A
            endif

		    if (local11 == 0)
                goto INSN_1808CA3DB
            endif

		    INSN_1808CA34A:

		    T item2 = .Item
		    System.Single single2 = data.Offset.z

		    [instruction error - managed method being called is null]
		      = .

		    INSN_1808CA3DB:

		    .Clear()

		    .Clear()

		    System.Boolean boolean2 = .CalculateDistance()

		    if (boolean2 == False)
                goto INSN_1808CA53D
            endif
		    ulong local25 = 0

		    System.Int32 length = .Length

		    if (length <= 0)
                goto INSN_1808CA53D
            endif

		    T item3 = .Item
		      = .

		    .Add()
		    local25 += 1

		    System.Int32 length2 = .Length

		    INSN_1808CA53D:

		    System.Int32 length3 = .Length
		    Unity.Entities.Entity contextEntity3 = data.ContextEntity

		    T item4 = .Item
		      = .

		    System.Boolean boolean3 = ProjectM.Scripting.HitFilterUtility.Check()

		    if (boolean3 != False)
                goto INSN_1808CA5E6
            endif

		    .RemoveAt(length3) //(Int32 index)

		    INSN_1808CA5E6:

		    System.Int32 length4 = .Length

		    if (length4 <= 0)
                goto INSN_1808CA6AB
            endif

		    System.Int32 length5 = .Length

		    System.Int32 length6 = .Length

		    .Add()

		    Unity.Collections.NativeArray`1<T> nativeArray = Unity.Collections.NativeList`1.op_Implicit()

		    .AddRange()

		    INSN_1808CA6AB:
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.TriggerSystem/ProjectM.Scripting.<>c__DisplayClass_OverlappingSphere
	System.Void ReadFromDisplayClass(ProjectM.Scripting.TriggerSystem/<>c__DisplayClass13_0& displayClass)
		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> getTranslation = displayClass.getTranslation
		Unity.Entities.LookupCache m_Cache = displayClass.getTranslation.m_Cache
		this.getTranslation = getTranslation
		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> getRotation = displayClass.getRotation
		this. = m_Cache
		Unity.Entities.LookupCache m_Cache2 = displayClass.getRotation.m_Cache
		this.getRotation = getRotation
		Unity.Collections.NativeList`1<ProjectM.Scripting.HitResult> tempEntitiesHits = displayClass.tempEntitiesHits
		this.getRotation.m_Cache = m_Cache2
		Unity.Physics.Broadphase broadphase = displayClass.collisionWorld.Broadphase
		this.tempEntitiesHits = tempEntitiesHits
		Unity.Collections.NativeList`1<Unity.Physics.DistanceHit> tempDistanceHits = displayClass.tempDistanceHits
		this.tempDistanceHits = tempDistanceHits
		Unity.Physics.CollisionWorld collisionWorld = displayClass.collisionWorld
		this.collisionWorld = collisionWorld
		  = displayClass.
		this.collisionWorld.Broadphase = broadphase
		  = displayClass.
		this. = collisionWorld
		  = displayClass.
		this. = broadphase
		  = displayClass.
		this. = collisionWorld
		  = displayClass.
		this. = broadphase
		this. = collisionWorld
		  = displayClass.
		this. = collisionWorld
		this.getTranslation = broadphase
		this. = collisionWorld
		this.getRotation = broadphase
		this.getRotation.m_Cache = collisionWorld
		this.tempEntitiesHits = broadphase
		this.tempDistanceHits = collisionWorld
		this.collisionWorld = broadphase
		this.teamChecker = collisionWorld
		this.teamChecker = broadphase
		this.teamChecker = collisionWorld
		this.teamChecker = broadphase
		this.teamChecker = collisionWorld
		this.teamChecker = broadphase
		this.teamChecker = collisionWorld
		this.teamChecker = broadphase
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Health> getHealth = displayClass.getHealth
		Unity.Entities.LookupCache m_Cache3 = displayClass.getHealth.m_Cache
		this.getHealth = getHealth
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Dead> getDead = displayClass.getDead
		this.getHealth.m_Cache = m_Cache3
		Unity.Entities.LookupCache m_Cache4 = displayClass.getDead.m_Cache
		this.getDead = getDead
		Unity.Collections.NativeList`1<ProjectM.Scripting.HitResult> allHits = displayClass.allHits
		this.getDead.m_Cache = m_Cache4
		this.allHits = allHits
		Unity.Collections.NativeList`1<ProjectM.Scripting.TriggerSystem/Result> results = displayClass.results
		this.results = results
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.TriggerSystem/ProjectM.Scripting.<>c__DisplayClass_OverlappingSphere
	System.Void WriteToDisplayClass(ProjectM.Scripting.TriggerSystem/<>c__DisplayClass13_0& displayClass)
		  = this.
		displayClass.getTranslation = constant1
		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> getRotation = this.getRotation
		displayClass.getTranslation.m_Cache = 
		Unity.Entities.LookupCache m_Cache = this.getRotation.m_Cache
		displayClass.getRotation = getRotation
		Unity.Collections.NativeList`1<ProjectM.Scripting.HitResult> tempEntitiesHits = this.tempEntitiesHits
		displayClass.getRotation.m_Cache = m_Cache
		Unity.Physics.Broadphase broadphase = this.collisionWorld.Broadphase
		displayClass.tempEntitiesHits = tempEntitiesHits
		Unity.Collections.NativeList`1<Unity.Physics.DistanceHit> tempDistanceHits = this.tempDistanceHits
		displayClass.tempDistanceHits = tempDistanceHits
		Unity.Physics.CollisionWorld collisionWorld = this.collisionWorld
		displayClass.collisionWorld = collisionWorld
		  = this.
		displayClass.collisionWorld.Broadphase = broadphase
		  = this.
		displayClass. = collisionWorld
		  = this.
		displayClass. = broadphase
		  = this.
		displayClass. = collisionWorld
		  = this.
		displayClass. = broadphase
		displayClass. = collisionWorld
		  = this.
		this. = collisionWorld
		this.getTranslation = broadphase
		this. = collisionWorld
		this.getRotation = broadphase
		this.getRotation.m_Cache = collisionWorld
		this.tempEntitiesHits = broadphase
		this.tempDistanceHits = collisionWorld
		this.collisionWorld = broadphase
		displayClass.teamChecker = collisionWorld
		displayClass.teamChecker = broadphase
		displayClass.teamChecker = collisionWorld
		displayClass.teamChecker = broadphase
		displayClass.teamChecker = collisionWorld
		displayClass.teamChecker = broadphase
		displayClass.teamChecker = collisionWorld
		displayClass.teamChecker = broadphase
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Health> getHealth = this.getHealth
		Unity.Entities.LookupCache m_Cache2 = this.getHealth.m_Cache
		displayClass.getHealth = getHealth
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Dead> getDead = this.getDead
		displayClass.getHealth.m_Cache = m_Cache2
		Unity.Entities.LookupCache m_Cache3 = this.getDead.m_Cache
		displayClass.getDead = getDead
		Unity.Collections.NativeList`1<ProjectM.Scripting.HitResult> allHits = this.allHits
		displayClass.getDead.m_Cache = m_Cache3
		displayClass.allHits = allHits
		Unity.Collections.NativeList`1<ProjectM.Scripting.TriggerSystem/Result> results = this.results
		displayClass.results = results
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.TriggerSystem/ProjectM.Scripting.<>c__DisplayClass_OverlappingSphere
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Scripting.TriggerSystem/ProjectM.Scripting.<>c__DisplayClass_OverlappingSphere/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.TriggerSystem/ProjectM.Scripting.<>c__DisplayClass_OverlappingSphere
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Scripting.TriggerSystem/ProjectM.Scripting.<>c__DisplayClass_OverlappingSphere/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.Scripting.Trigger trigger = runtimes.For(local5) //(Int32 i)

		    ProjectM.Scripting.Trigger_OverlappingSphere trigger_OverlappingSphere = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.TriggerSystem/ProjectM.Scripting.<>c__DisplayClass_OverlappingSphere
	System.Void ScheduleTimeInitialize(ProjectM.Scripting.TriggerSystem componentSystem, ProjectM.Scripting.TriggerSystem/<>c__DisplayClass13_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(TriggerSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass13_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Translation_0 = constant10
		this._ComponentDataFromEntity_Translation_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.TriggerSystem/ProjectM.Scripting.<>c__DisplayClass_OverlappingSphere
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Scripting.TriggerSystem/ProjectM.Scripting.<>c__DisplayClass_OverlappingSphere/ProjectM.Scripting.RunWithoutJobSystem_0000138E$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.TriggerSystem/ProjectM.Scripting.<>c__DisplayClass_OverlappingSphere
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Scripting.TriggerSystem/ProjectM.Scripting.<>c__DisplayClass_OverlappingSphere <>c__DisplayClass_OverlappingSphere = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Scripting.TriggerSystem/ProjectM.Scripting.<>c__DisplayClass_OverlappingSphere>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Scripting.TriggerSystem/ProjectM.Scripting.<>c__DisplayClass_OverlappingSphere>()
		return


