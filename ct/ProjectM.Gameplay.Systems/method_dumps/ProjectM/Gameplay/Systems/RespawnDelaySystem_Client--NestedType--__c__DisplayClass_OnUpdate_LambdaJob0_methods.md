Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.RespawnDelaySystem_Client/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.RespawnDelay& respawnDelay, ProjectM.Buff& buff, ProjectM.SpellTarget& spellTarget, ProjectM.LifeTime& lifeTime, ProjectM.Age& age)

		T item = .Item
		  = .

		System.Single height = ProjectM.Physics.Raycasting.GetHeight()

		.set_Item()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.RespawnDelaySystem_Client/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.RespawnDelaySystem_Client/<>c__DisplayClass2_0& displayClass)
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
		this. = collisionWorld
		  = displayClass.
		this.collisionWorld = constant1
		  = displayClass.
		this. = collisionWorld
		  = displayClass.
		this. = constant1
		  = displayClass.
		this. = collisionWorld
		  = displayClass.
		this. = constant1
		  = displayClass.
		this. = collisionWorld
		this. = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.RespawnDelaySystem_Client/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.RespawnDelaySystem_Client/<>c__DisplayClass2_0& displayClass)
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
		displayClass. = constant1
		  = this.
		displayClass.<>4__this = constant2
		  = this.
		displayClass. = constant1
		  = this.
		displayClass. = constant2
		  = this.
		displayClass. = constant1
		  = this.
		displayClass. = constant2
		  = this.
		displayClass. = constant1
		displayClass. = constant2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.RespawnDelaySystem_Client/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.RespawnDelaySystem_Client/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.SpellTarget> runtime_spellTarget = runtimes.runtime_spellTarget
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.RespawnDelaySystem_Client/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.RespawnDelaySystem_Client/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.RespawnDelay respawnDelay = runtimes.For(local5) //(Int32 i)

		    ProjectM.Buff buff = .For(local5) //(Int32 i)

		    ProjectM.SpellTarget spellTarget = .For(local5) //(Int32 i)

		    ProjectM.LifeTime lifeTime = .For(local5) //(Int32 i)

		    ProjectM.Age age = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.RespawnDelaySystem_Client/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.RespawnDelaySystem_Client componentSystem, ProjectM.Gameplay.Systems.RespawnDelaySystem_Client/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(RespawnDelaySystem_Client componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Translation_0 = constant9
		this._ComponentDataFromEntity_Translation_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.RespawnDelaySystem_Client/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.RespawnDelaySystem_Client/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.Gameplay.Systems.RunWithoutJobSystem_00001607$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.RespawnDelaySystem_Client/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.RespawnDelaySystem_Client/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.RespawnDelaySystem_Client/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.RespawnDelaySystem_Client/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


