Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Spawn_TravelBuffSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.TravelBuff& travelBuff, ProjectM.LifeTime& lifeTime, ProjectM.TravelBuffSpawn& spawnTravelBuff, ProjectM.Buff& buff, Unity.Transforms.Translation& translation, Unity.Transforms.Rotation& rotation, ProjectM.EntityOwner& owner)
		ulong local8 = 0

		if (spawnTravelBuff.GetStartPositionFromBuffTarget != False)

		    System.Boolean boolean = .HasComponent()

		    if (boolean != False)

		        Unity.Transforms.Translation item = .Item
		          = item.
		    endif
            

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 == False)
                goto INSN_18064118A
            endif

		    ProjectM.MapCollision item2 = .Item
		    System.Single single = item2.Result.CollisionNormal.y

		    INSN_18064118A:
		    ulong local15 = 0

		    if (constant22 == 0)
                goto INSN_1806412E2
            endif

		    if (constant22 == 1)
                goto INSN_1806416BA
            endif

		    if (constant22 == 2)
                goto INSN_1806416A2
            endif

		    if (constant22 == 3)
                goto INSN_1806412DB
            endif

		    if (constant22 != 4)
                goto INSN_18064132A
            endif

		    System.Boolean boolean3 = .HasComponent()

		    if (boolean3 == False)
                goto INSN_18064132A
            endif

		    Unity.Transforms.Translation item3 = .Item
		      = item3.

		    INSN_1806412DB:

		    INSN_1806412E2:

		    System.Boolean boolean4 = .HasComponent()

		    if (boolean4 == False)
                goto INSN_18064132A
            endif

		    ProjectM.EntityAimData item4 = .Item

		    INSN_18064132A:
		    System.Single randomOffsetRadius = spawnTravelBuff.RandomOffsetRadius

		    if (randomOffsetRadius <= local15)
                goto INSN_18064141A
            endif

		    Unity.Mathematics.float2 float2 = this.NextFloat2Direction()
		    this.random = constant40
		    System.Single local25 =  * spawnTravelBuff.RandomOffsetRadius
		    randomOffsetRadius = local25
		      = randomOffsetRadius * .
		      = local25 * .
		    local20 = randomOffsetRadius

		    INSN_18064141A:

		    if (spawnTravelBuff.IgnoreAllCollision != False)
                goto INSN_1806415E0
            endif
		    System.Boolean denyLowerHeight = travelBuff.DenyLowerHeight
		    System.Boolean stopAtHighCollision = travelBuff.StopAtHighCollision
		    System.Single extraDistanceAllowed = travelBuff.ExtraDistanceAllowed
		    System.Single maxHeightDiff = travelBuff.MaxHeightDiff
		      = this.
		      = this.
		      = this.
		      = this.
		      = this.
		      = this.

		    Unity.Mathematics.float3 targetPositionFromInput = ProjectM.TravelBuff.GetTargetPositionFromInput()
		    System.Single single2 = targetPositionFromInput.z

		    INSN_1806415E0:

		    if (spawnTravelBuff.ScaleDuration == False)
                goto INSN_18064163B
            endif

		    System.Single single3 = Unity.Mathematics.math.length()

		    if (spawnTravelBuff.ScaleDuration == False)
                goto INSN_180641622
            endif

		    INSN_180641622:
		    System.Single maxDuration = spawnTravelBuff.MaxDuration
		    lifeTime.Duration = maxDuration

		    INSN_18064163B:
		    travelBuff. = single2
		    travelBuff.EndPosition.z = single2
		    return

		    INSN_1806416A2:

		    INSN_1806416BA:
		    this.random = constant48
		    single3 = local45
		    maxDuration = local45



	Generated Pseudocode:

	Declaring Type: ProjectM.Spawn_TravelBuffSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Spawn_TravelBuffSystem/<>c__DisplayClass7_0& displayClass)
		Unity.Physics.CollisionWorld collisionWorld = displayClass.collisionWorld
		Unity.Mathematics.Random random = displayClass.random
		Unity.Physics.Broadphase broadphase = displayClass.collisionWorld.Broadphase
		this.random = random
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
		il2cppMethodInfo. = collisionWorld
		  = random.
		il2cppMethodInfo. = constant1
		  = random.
		il2cppMethodInfo. = collisionWorld
		  = random.
		il2cppMethodInfo. = constant1
		  = random.
		il2cppMethodInfo. = collisionWorld
		  = random.
		il2cppMethodInfo. = constant1
		  = random.
		il2cppMethodInfo. = collisionWorld
		il2cppMethodInfo. = constant1
		this.mapData = collisionWorld
		this.mapData = constant1
		this.mapData = collisionWorld
		this.mapData = constant1
		this.mapData = collisionWorld
		this.mapData = constant1
		this.mapData = collisionWorld
		this.mapData = constant1
		this.mapData = collisionWorld
		this.mapData = constant1
		this.mapData = collisionWorld
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Spawn_TravelBuffSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Spawn_TravelBuffSystem/<>c__DisplayClass7_0& displayClass)
		Unity.Physics.CollisionWorld collisionWorld = this.collisionWorld
		Unity.Physics.Broadphase broadphase = this.collisionWorld.Broadphase
		displayClass.random = constant1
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
		//UNKNOWN CLASS OFFSET READ HERE
		displayClass. = collisionWorld
		  = this.
		il2cppMethodInfo. = collisionWorld
		//UNKNOWN CLASS OFFSET READ HERE
		il2cppMethodInfo. = broadphase
		//UNKNOWN CLASS OFFSET READ HERE
		il2cppMethodInfo. = collisionWorld
		//UNKNOWN CLASS OFFSET READ HERE
		il2cppMethodInfo. = broadphase
		il2cppMethodInfo. = collisionWorld
		//UNKNOWN CLASS OFFSET READ HERE
		il2cppMethodInfo. = broadphase
		//UNKNOWN CLASS OFFSET READ HERE
		il2cppMethodInfo. = collisionWorld
		il2cppMethodInfo. = broadphase
		displayClass.mapData = collisionWorld
		displayClass.mapData = broadphase
		displayClass.mapData = collisionWorld
		displayClass.mapData = broadphase
		displayClass.mapData = collisionWorld
		displayClass.mapData = broadphase
		displayClass.mapData = collisionWorld
		displayClass.mapData = broadphase
		displayClass.mapData = collisionWorld
		displayClass.mapData = broadphase
		displayClass.mapData = collisionWorld
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Spawn_TravelBuffSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Spawn_TravelBuffSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.TravelBuffSpawn> runtime_spawnTravelBuff = runtimes.runtime_spawnTravelBuff
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<Unity.Transforms.Translation> runtime_translation = runtimes.runtime_translation
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Spawn_TravelBuffSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Spawn_TravelBuffSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.TravelBuff travelBuff = runtimes.For(local5) //(Int32 i)

		    ProjectM.LifeTime lifeTime = .For(local5) //(Int32 i)

		    ProjectM.TravelBuffSpawn travelBuffSpawn = .For(local5) //(Int32 i)

		    ProjectM.Buff buff = .For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    Unity.Transforms.Rotation rotation = .For(local5) //(Int32 i)

		    ProjectM.EntityOwner entityOwner = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Spawn_TravelBuffSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Spawn_TravelBuffSystem componentSystem, ProjectM.Spawn_TravelBuffSystem/<>c__DisplayClass7_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(Spawn_TravelBuffSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass7_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Translation_0 = constant14
		this._ComponentDataFromEntity_Translation_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.MapCollision> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.MapCollision>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_MapCollision_1 = constant18
		this._ComponentDataFromEntity_MapCollision_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityAimData> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.EntityAimData>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_EntityAimData_2 = constant20
		this._ComponentDataFromEntity_EntityAimData_2.m_Cache = m_Cache3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Spawn_TravelBuffSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Spawn_TravelBuffSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_00000540$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Spawn_TravelBuffSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Spawn_TravelBuffSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Spawn_TravelBuffSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Spawn_TravelBuffSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


