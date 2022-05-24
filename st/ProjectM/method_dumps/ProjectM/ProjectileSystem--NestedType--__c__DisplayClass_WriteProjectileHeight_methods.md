Type: <>c__DisplayClass_WriteProjectileHeight


	Generated Pseudocode:

	Declaring Type: ProjectM.ProjectileSystem/ProjectM.<>c__DisplayClass_WriteProjectileHeight
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.ProjectileSnapToHeight& height, Unity.Transforms.Translation& translation, ProjectM.LastTranslation& lastTranslation, ProjectM.GetOwnerTranslationOnSpawn& getOwnerTranslationOnSpawn)

		System.Boolean boolean = this.HasComponent(entity) //(Entity entity)

		if (boolean != False)

		    T item = .Item
		endif
        
		ulong local9 = 0

		if ( != local9)
            goto INSN_1846DC4FC
        endif
		  = translation.

		..ctor(entity) //(T value)
		height.Height = local9

		INSN_1846DC4FC:
		  = translation.

		System.Single height = ProjectM.Physics.Raycasting.GetHeight()

		System.Single value = height.Value
		value = height

		..ctor()
		height.Height = local9
		translation. = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ProjectileSystem/ProjectM.<>c__DisplayClass_WriteProjectileHeight
	System.Void ReadFromDisplayClass(ProjectM.ProjectileSystem/<>c__DisplayClass2_0& displayClass)
		  = displayClass.
		this.getOffsetTranslationOnSpawn = constant1
		Unity.Physics.CollisionWorld collisionWorld = displayClass.collisionWorld
		this. = 
		Unity.Physics.Broadphase broadphase = displayClass.collisionWorld.Broadphase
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
		  = displayClass.
		this.getOffsetTranslationOnSpawn = constant2
		Unity.Physics.CollisionWorld collisionWorld2 = displayClass.collisionWorld
		this. = collisionWorld
		Unity.Physics.Broadphase broadphase2 = displayClass.collisionWorld.Broadphase
		this.collisionWorld = collisionWorld2
		  = displayClass.
		this.collisionWorld.Broadphase = broadphase2
		  = displayClass.
		this. = collisionWorld2
		  = displayClass.
		this. = broadphase2
		this. = collisionWorld2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ProjectileSystem/ProjectM.<>c__DisplayClass_WriteProjectileHeight
	System.Void WriteToDisplayClass(ProjectM.ProjectileSystem/<>c__DisplayClass2_0& displayClass)
		  = this.
		displayClass.getOffsetTranslationOnSpawn = constant1
		Unity.Physics.CollisionWorld collisionWorld = this.collisionWorld
		displayClass. = 
		Unity.Physics.Broadphase broadphase = this.collisionWorld.Broadphase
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
		displayClass. = collisionWorld
		  = this.
		displayClass.getOffsetTranslationOnSpawn = constant2
		Unity.Physics.CollisionWorld collisionWorld2 = this.collisionWorld
		displayClass. = collisionWorld
		Unity.Physics.Broadphase broadphase2 = this.collisionWorld.Broadphase
		displayClass.collisionWorld = collisionWorld2
		  = this.
		displayClass.collisionWorld.Broadphase = broadphase2
		  = this.
		displayClass. = collisionWorld2
		  = this.
		displayClass. = broadphase2
		displayClass. = collisionWorld2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ProjectileSystem/ProjectM.<>c__DisplayClass_WriteProjectileHeight
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.ProjectileSystem/ProjectM.<>c__DisplayClass_WriteProjectileHeight/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<Unity.Transforms.Translation> runtime_translation = runtimes.runtime_translation
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ProjectileSystem/ProjectM.<>c__DisplayClass_WriteProjectileHeight
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ProjectileSystem/ProjectM.<>c__DisplayClass_WriteProjectileHeight/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.ProjectileSnapToHeight projectileSnapToHeight = .For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    ProjectM.LastTranslation lastTranslation = .For(local5) //(Int32 i)

		    ProjectM.GetOwnerTranslationOnSpawn getOwnerTranslationOnSpawn = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ProjectileSystem/ProjectM.<>c__DisplayClass_WriteProjectileHeight
	System.Void ScheduleTimeInitialize(ProjectM.ProjectileSystem componentSystem, ProjectM.ProjectileSystem/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ProjectileSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ProjectileSystem/ProjectM.<>c__DisplayClass_WriteProjectileHeight
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		if (constant1 == 0)
		endif
        

		ProjectM.ProjectileSystem/ProjectM.<>c__DisplayClass_WriteProjectileHeight/ProjectM.RunWithoutJobSystem_00000FBD$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ProjectileSystem/ProjectM.<>c__DisplayClass_WriteProjectileHeight
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ProjectileSystem/ProjectM.<>c__DisplayClass_WriteProjectileHeight <>c__DisplayClass_WriteProjectileHeight = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ProjectileSystem/ProjectM.<>c__DisplayClass_WriteProjectileHeight>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.ProjectileSystem/ProjectM.<>c__DisplayClass_WriteProjectileHeight>()
		return


