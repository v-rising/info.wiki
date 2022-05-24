Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.TargetAOESystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.TargetAoE& targetAoE, ProjectM.LifeTime& lifeTime, Unity.Transforms.Translation& translation, ProjectM.EntityOwner& entityOwner)
		ulong local6 = 0
		System.Single mapCollisionRadius = targetAoE.MapCollisionRadius
		targetAoE. = float3
		ulong local8 = 0

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean != False)
		      = .

		    if (boolean == False)

		        if (boolean == False)

		            if (boolean == False)

		                ProjectM.EntityAimData item = .Item
		                Unity.Mathematics.Random random = this.random
		                System.Single single = item.ProjectileAimPosition.z
		                  = targetAoE.

		                Unity.Mathematics.float3 float3 = random.CalculateEndPosition()
		                System.Single single2 = float3.z
		                targetAoE.EndPosition.z = single2
		            else
		                  = targetAoE.
		                System.Single throwMaxHeightDiff = targetAoE.ThrowMaxHeightDiff

		                Unity.Mathematics.float2 float2 = ProjectM.TravelBuffHelpers.FindTravelEndPosition<ProjectM.Tiles.TileMapCollisionMath/MapData, ProjectM.Tiles.TileMapCollisionMath/MapData/CollisionCheck>()
		                targetAoE.EndPosition = local6
		                targetAoE.EndPosition.z = local6

		                System.Single height = ProjectM.Physics.Raycasting.GetHeight()
		                targetAoE.EndPosition.y = height

		                System.Single single3 = Unity.Mathematics.math.length()
		                System.Single minRange = targetAoE.MinRange
		            endif
                    
		            Unity.Mathematics.Random random2 = this.random
		            System.UInt32 local42 = random2.state
		            this.random = local42
		            System.Single local43 = minRange * targetAoE.MaxRandomTimeAdded
		            lifeTime.Duration = local43
		            System.Single single4 = targetAoE.EndPosition.z
		            return



	Generated Pseudocode:

	Declaring Type: ProjectM.TargetAOESystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.TargetAOESystem/<>c__DisplayClass5_0& displayClass)
		Unity.Physics.CollisionWorld collisionWorld = displayClass.collisionWorld
		Unity.Physics.Broadphase broadphase = displayClass.collisionWorld.Broadphase
		this.collisionWorld = collisionWorld
		  = displayClass.
		this. = broadphase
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
		il2cppMethodInfo. = broadphase
		il2cppMethodInfo. = collisionWorld
		il2cppMethodInfo. = broadphase
		il2cppMethodInfo. = collisionWorld
		il2cppMethodInfo. = broadphase
		il2cppMethodInfo. = collisionWorld
		il2cppMethodInfo. = broadphase
		this.mapData = collisionWorld
		this.mapData = broadphase
		this.mapData = collisionWorld
		this.mapData = broadphase
		this.mapData = collisionWorld
		this.mapData = broadphase
		this.mapData = collisionWorld
		this.mapData = broadphase
		this.mapData = collisionWorld
		Unity.Mathematics.Random random = displayClass.random
		this.mapData = broadphase
		this.random = random
		this.mapData = collisionWorld
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TargetAOESystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.TargetAOESystem/<>c__DisplayClass5_0& displayClass)
		  = this.
		displayClass.collisionWorld = constant1
		  = this.
		displayClass.collisionWorld.Broadphase = 
		  = this.
		displayClass. = constant1
		  = this.
		displayClass. = 
		  = this.
		displayClass. = constant1
		  = this.
		displayClass. = 
		displayClass. = constant1
		  = this.
		il2cppMethodInfo. = constant1
		il2cppMethodInfo. = 
		il2cppMethodInfo. = constant1
		il2cppMethodInfo. = 
		il2cppMethodInfo. = constant1
		il2cppMethodInfo. = 
		il2cppMethodInfo. = constant1
		il2cppMethodInfo. = 
		displayClass.mapData = constant1
		displayClass.mapData = 
		displayClass.mapData = constant1
		displayClass.mapData = 
		displayClass.mapData = constant1
		displayClass.mapData = 
		displayClass.mapData = constant1
		displayClass.mapData = 
		displayClass.mapData = constant1
		Unity.Mathematics.Random random = this.random
		displayClass.mapData = 
		displayClass.random = random
		displayClass.mapData = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TargetAOESystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.TargetAOESystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.LifeTime> runtime_lifeTime = runtimes.runtime_lifeTime
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TargetAOESystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.TargetAOESystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.TargetAoE targetAoE = .For(local5) //(Int32 i)

		    ProjectM.LifeTime lifeTime = .For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    ProjectM.EntityOwner entityOwner = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TargetAOESystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.TargetAOESystem componentSystem, ProjectM.TargetAOESystem/<>c__DisplayClass5_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(TargetAOESystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass5_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityAimData> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.EntityAimData>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_EntityAimData_0 = constant10
		this._ComponentDataFromEntity_EntityAimData_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TargetAOESystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		if (constant1 == 0)
		endif
        

		ProjectM.TargetAOESystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_00000E12$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TargetAOESystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.TargetAOESystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.TargetAOESystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.TargetAOESystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


