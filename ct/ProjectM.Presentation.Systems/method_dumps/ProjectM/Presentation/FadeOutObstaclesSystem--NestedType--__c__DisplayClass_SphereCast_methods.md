Type: <>c__DisplayClass_SphereCast


	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.FadeOutObstaclesSystem/ProjectM.Presentation.<>c__DisplayClass_SphereCast
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Presentation.FadeOutObstacles& fadeOutObstacles, Unity.Transforms.Translation& translation, ProjectM.CheckOnScreen& checkOnScreen)

		if (constant13 == 1)

		    [instruction error - managed method being called is null]

		    if (Raycasting != 0)
                goto INSN_1821FA50E
            endif
		endif
        

		if (this.IsFlying != False)
            goto INSN_1821FA50E
        endif
		ProjectM.ModifiableBool enabled = fadeOutObstacles.Enabled

		System.Boolean boolean = ProjectM.ModifiableBool.op_Implicit(enabled) //(ModifiableBool e)

		if (boolean == False)
            goto INSN_1821FA50E
        endif

		[instruction error - managed method being called is null]
		System.Int64 local13 = 0x38000000
		ulong local14 = 0

		if (boolean == False)
            goto INSN_1821FA1D4
        endif
		Unity.Mathematics.half maxHeightDifference = fadeOutObstacles.MaxHeightDifference
		System.UInt16 local16 = maxHeightDifference.value
		local13 += local16
		System.UInt16 local17 = maxHeightDifference.value

		if ( <= local14)
            goto INSN_1821FA015
        endif
		System.Single single = this.localTranslation.y
		System.UInt16 local19 = maxHeightDifference.value
		  =  * .

		if (single > )
            goto INSN_1821FA4DC
        endif

		INSN_1821FA015:
		Unity.Mathematics.half maxDistance = fadeOutObstacles.MaxDistance
		System.UInt16 local21 = maxDistance.value
		local13 += local21
		System.UInt16 local22 = maxDistance.value

		if ( <= local14)
            goto INSN_1821FA169
        endif
		  = translation.
		System.Single single2 = this.localTranslation.z
		System.UInt16 local24 = maxDistance.value
		  = single * .

		if ( > single)
            goto INSN_1821FA4DC
        endif

		INSN_1821FA169:

		System.Boolean boolean2 = .HasComponent(entity) //(Entity entity)

		if (boolean2 == False)
            goto INSN_1821FA1D4
        endif

		T item = .Item
		  = .

		[instruction error - managed method being called is null]

		if (boolean2 == False)
            goto INSN_1821FA4DC
        endif

		INSN_1821FA1D4:
		  = translation.
		System.Single single3 = this.cameraPosition.z
		ulong local29 = 0
		single2 = single

		Unity.Mathematics.float3 float3 = Unity.Mathematics.math.normalizesafe()
		local13 += constant37
		System.Single single4 = float3.z

		.Clear()
		System.Int32 groupIndex = this.collisionFilter.GroupIndex
		local13 += constant42
		ulong local35 = 0

		System.Boolean boolean3 = ProjectM.Physics.Raycasting.SphereCast()

		if (boolean3 == False)
            goto INSN_1821FA4DC
        endif

		System.Int32 length = .Length

		if (length <= 0)
            goto INSN_1821FA4DC
        endif

		T item2 = .Item
		  = .

		System.Boolean boolean4 = .Add()
		local35 += 1

		System.Int32 length2 = .Length

		INSN_1821FA4DC:

		INSN_1821FA50E:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.FadeOutObstaclesSystem/ProjectM.Presentation.<>c__DisplayClass_SphereCast
	System.Void ReadFromDisplayClass(ProjectM.Presentation.FadeOutObstaclesSystem/<>c__DisplayClass9_0& displayClass)
		Unity.Physics.Broadphase broadphase = displayClass.collisionWorld.Broadphase
		Unity.Collections.NativeList`1<Unity.Physics.ColliderCastHit> hits = displayClass.hits
		this.fadeOutMode = constant1
		Unity.Entities.Entity localCharacter = displayClass.localCharacter
		this.hits = hits
		this.localCharacter = localCharacter
		System.Boolean isFlying = displayClass.IsFlying
		Unity.Physics.CollisionWorld collisionWorld = displayClass.collisionWorld
		this.IsFlying = isFlying
		System.Single single = displayClass.localTranslation.z
		this.collisionWorld = collisionWorld
		this.localTranslation.z = single
		  = displayClass.
		System.Single single2 = displayClass.cameraPosition.z
		this.collisionWorld.Broadphase = broadphase
		this.cameraPosition.z = single2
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
		  = single2.
		this.fadeOutMode = constant2
		  = single2.
		this.localTranslation = collisionWorld
		  = single2.
		this.cameraPosition.y = constant2
		  = single2.
		this.hits.m_DeprecatedAllocator = collisionWorld
		  = single2.
		this. = constant2
		  = single2.
		System.Int32 groupIndex = displayClass.collisionFilter.GroupIndex
		this. = collisionWorld
		Unity.Collections.NativeHashSet`1<Unity.Entities.Entity> uniqueHitsHashSet = displayClass.uniqueHitsHashSet
		this.collisionFilter.GroupIndex = groupIndex
		this. = constant2
		this.uniqueHitsHashSet = uniqueHitsHashSet
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.FadeOutObstaclesSystem/ProjectM.Presentation.<>c__DisplayClass_SphereCast
	System.Void WriteToDisplayClass(ProjectM.Presentation.FadeOutObstaclesSystem/<>c__DisplayClass9_0& displayClass)
		Unity.Physics.Broadphase broadphase = this.collisionWorld.Broadphase
		Unity.Collections.NativeList`1<Unity.Physics.ColliderCastHit> hits = this.hits
		displayClass.fadeOutMode = constant1
		Unity.Entities.Entity localCharacter = this.localCharacter
		displayClass.hits = hits
		displayClass.localCharacter = localCharacter
		System.Boolean isFlying = this.IsFlying
		Unity.Physics.CollisionWorld collisionWorld = this.collisionWorld
		displayClass.IsFlying = isFlying
		System.Single single = this.localTranslation.z
		displayClass.collisionWorld = collisionWorld
		displayClass.localTranslation.z = single
		  = this.
		System.Single single2 = this.cameraPosition.z
		displayClass.collisionWorld.Broadphase = broadphase
		displayClass.cameraPosition.z = single2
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
		  = single2.
		this.fadeOutMode = constant2
		  = single2.
		this.localTranslation = collisionWorld
		  = single2.
		this.cameraPosition.y = constant2
		  = single2.
		this.hits.m_DeprecatedAllocator = collisionWorld
		  = single2.
		this. = constant2
		  = single2.
		System.Int32 groupIndex = this.collisionFilter.GroupIndex
		this. = collisionWorld
		Unity.Collections.NativeHashSet`1<Unity.Entities.Entity> uniqueHitsHashSet = this.uniqueHitsHashSet
		displayClass.collisionFilter.GroupIndex = groupIndex
		this. = constant2
		displayClass.uniqueHitsHashSet = uniqueHitsHashSet
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.FadeOutObstaclesSystem/ProjectM.Presentation.<>c__DisplayClass_SphereCast
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Presentation.FadeOutObstaclesSystem/ProjectM.Presentation.<>c__DisplayClass_SphereCast/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<Unity.Transforms.Translation> runtime_translation = runtimes.runtime_translation
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.FadeOutObstaclesSystem/ProjectM.Presentation.<>c__DisplayClass_SphereCast
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Presentation.FadeOutObstaclesSystem/ProjectM.Presentation.<>c__DisplayClass_SphereCast/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Presentation.FadeOutObstacles fadeOutObstacles = .For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    ProjectM.CheckOnScreen checkOnScreen = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.FadeOutObstaclesSystem/ProjectM.Presentation.<>c__DisplayClass_SphereCast
	System.Void ScheduleTimeInitialize(ProjectM.Presentation.FadeOutObstaclesSystem componentSystem, ProjectM.Presentation.FadeOutObstaclesSystem/<>c__DisplayClass9_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(FadeOutObstaclesSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass9_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Health> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Health>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Health_0 = constant10
		this._ComponentDataFromEntity_Health_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.FadeOutObstaclesSystem/ProjectM.Presentation.<>c__DisplayClass_SphereCast
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Presentation.FadeOutObstaclesSystem/ProjectM.Presentation.<>c__DisplayClass_SphereCast/ProjectM.Presentation.RunWithoutJobSystem_00000181$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.FadeOutObstaclesSystem/ProjectM.Presentation.<>c__DisplayClass_SphereCast
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Presentation.FadeOutObstaclesSystem/ProjectM.Presentation.<>c__DisplayClass_SphereCast <>c__DisplayClass_SphereCast = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Presentation.FadeOutObstaclesSystem/ProjectM.Presentation.<>c__DisplayClass_SphereCast>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Presentation.FadeOutObstaclesSystem/ProjectM.Presentation.<>c__DisplayClass_SphereCast>()
		return


