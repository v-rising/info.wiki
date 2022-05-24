Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.ProjectileSystem_Spawn_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.SpellMovement& spellMovement, ProjectM.Projectile& projectile, ProjectM.LifeTime& lifeTime, Unity.Transforms.Translation& translation, Unity.Transforms.Rotation& rotation, ProjectM.EntityOwner& entityOwner)
		projectile.StartPosition.z = 0

		System.Boolean boolean = this.HasComponent(entity) //(Entity entity)

		if (boolean != False)
		      = .

		    if (boolean == False)

		        if (boolean == False)

		            if (boolean == False)

		                ProjectM.EntityAimData item = .Item
		                System.Single single = item.AimPositionPlane.y
		                System.Single single2 = item.ProjectileAimPosition.z

		                if (projectile.TravelToMouseCursor != False)

		                    System.Single single3 = Unity.Mathematics.math.length()
		                    System.Single minRange = projectile.MinRange

		                    if (minRange <= single3)

		                        if (constant16 > single3)
		                        endif
                                
		                        projectile.Range = minRange

		                        if (projectile.RecalculateLifetimeBasedOnTarget == False)
                                    goto INSN_181A34E7C
                                endif
		                    endif
                            
		                    return



	Generated Pseudocode:

	Declaring Type: ProjectM.ProjectileSystem_Spawn_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.ProjectileSystem_Spawn_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.Projectile> runtime_projectile = runtimes.runtime_projectile
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<Unity.Transforms.Translation> runtime_translation = runtimes.runtime_translation
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ProjectileSystem_Spawn_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ProjectileSystem_Spawn_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.SpellMovement spellMovement = .For(local5) //(Int32 i)

		    ProjectM.Projectile projectile = .For(local5) //(Int32 i)

		    ProjectM.LifeTime lifeTime = .For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    Unity.Transforms.Rotation rotation = .For(local5) //(Int32 i)

		    ProjectM.EntityOwner entityOwner = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ProjectileSystem_Spawn_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.ProjectileSystem_Spawn_Server componentSystem)

		.ScheduleTimeInitialize(componentSystem) //(ProjectileSystem_Spawn_Server componentSystem)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityAimData> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.EntityAimData>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_EntityAimData_0 = constant10
		this. = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ProjectileSystem_Spawn_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ProjectileSystem_Spawn_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_00000F98$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ProjectileSystem_Spawn_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ProjectileSystem_Spawn_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ProjectileSystem_Spawn_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.ProjectileSystem_Spawn_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


