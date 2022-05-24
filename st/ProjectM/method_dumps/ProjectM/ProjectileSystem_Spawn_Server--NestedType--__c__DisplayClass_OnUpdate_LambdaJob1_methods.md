Type: <>c__DisplayClass_OnUpdate_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.ProjectileSystem_Spawn_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void OriginalLambdaBody(ProjectM.SpellMovement& spellMovement, ProjectM.LifeTime& lifeTime, Unity.Transforms.Translation& translation, Unity.Transforms.Rotation& rotation, ProjectM.Projectile& projectile)
		  = translation.
		spellMovement. = 0
		  = translation.
		  = translation.
		spellMovement.TargetPosition.z = local7
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ProjectileSystem_Spawn_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.ProjectileSystem_Spawn_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<Unity.Transforms.Translation> runtime_translation = runtimes.runtime_translation
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ProjectileSystem_Spawn_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ProjectileSystem_Spawn_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.SpellMovement spellMovement = runtimes.For(local5) //(Int32 i)

		    ProjectM.LifeTime lifeTime = .For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    Unity.Transforms.Rotation rotation = .For(local5) //(Int32 i)

		    ProjectM.Projectile projectile = .For(local5) //(Int32 i)

		    .OriginalLambdaBody(spellMovement, lifeTime, translation, rotation, projectile) //(SpellMovement& spellMovement, LifeTime& lifeTime, Translation& translation, Rotation& rotation, Projectile& projectile)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ProjectileSystem_Spawn_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.ProjectileSystem_Spawn_Server componentSystem)

		this.ScheduleTimeInitialize(componentSystem) //(ProjectileSystem_Spawn_Server componentSystem)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ProjectileSystem_Spawn_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ProjectileSystem_Spawn_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/ProjectM.RunWithoutJobSystem_00000F9F$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ProjectileSystem_Spawn_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ProjectileSystem_Spawn_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1 <>c__DisplayClass_OnUpdate_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ProjectileSystem_Spawn_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.ProjectileSystem_Spawn_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1>()
		return


