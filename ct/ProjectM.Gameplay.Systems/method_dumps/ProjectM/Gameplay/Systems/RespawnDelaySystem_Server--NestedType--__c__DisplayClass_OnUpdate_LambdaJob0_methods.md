Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.RespawnDelaySystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.RespawnDelay& respawnDelay, ProjectM.Buff& buff, ProjectM.SpellTarget& spellTarget, ProjectM.LifeTime& lifeTime, ProjectM.Age& age)
		ulong local6 = 0
		ulong local7 = 0

		if (respawnDelay.TravelBuffSpawned == local6)

		    if (constant14 <= constant15)
		        respawnDelay.TravelBuffSpawned = True

		        System.Boolean boolean = this.TryGetValue()

		        if (boolean != False)

		            T item = this.Item
		            System.Int32 2 = 2
		              = .
		              = .
		            ulong local10 = 0

		            System.Boolean boolean2 = ProjectM.BuffUtility.TrySpawnBuff()

		            if (boolean2 != False)

		                T item2 = .Item
		                  = .

		                T item3 = .Item

		                [instruction error - managed method being called is null]
		                  = .

		                System.Single height = ProjectM.Physics.Raycasting.GetHeight()

		                T item4 = .Item
		                  = .
		                  = .
		                  = .

		                .SetComponent<ProjectM.TravelBuff>()

		                .SetComponent<Unity.Transforms.Translation>()
		                System.Boolean isInteractableSpell = spellTarget.IsInteractableSpell

		                .SetComponent<ProjectM.SpellTarget>()

		                T item5 = .Item

		                .SetComponent<Unity.Transforms.Rotation>()
		            endif
                    
		            return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.RespawnDelaySystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.RespawnDelaySystem_Server/<>c__DisplayClass5_0& displayClass)
		this.prefabMap = constant1
		EntityCommandBufferSafe spawnCommandBuffer = displayClass.spawnCommandBuffer
		this.spawnCommandBuffer = spawnCommandBuffer
		EntityCommandBufferSafe destroyCommandBuffer = displayClass.destroyCommandBuffer
		this.destroyCommandBuffer = destroyCommandBuffer
		System.Int64 local4 = 2
		this.getBuffComponentFuncs = destroyCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = destroyCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = destroyCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = destroyCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = destroyCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = destroyCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = destroyCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = destroyCommandBuffer
		this.getBuffComponentFuncs = local4
		this.collisionWorld = destroyCommandBuffer
		this.collisionWorld = 
		this.collisionWorld = destroyCommandBuffer
		this.collisionWorld = 
		this.collisionWorld = destroyCommandBuffer
		this.collisionWorld = 
		this.collisionWorld = destroyCommandBuffer
		this.collisionWorld = 
		this.collisionWorld = destroyCommandBuffer
		this.collisionWorld = 
		this.collisionWorld = destroyCommandBuffer
		this.collisionWorld = 
		this.collisionWorld = destroyCommandBuffer
		this.collisionWorld = 
		this.collisionWorld = destroyCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.RespawnDelaySystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.RespawnDelaySystem_Server/<>c__DisplayClass5_0& displayClass)
		displayClass.prefabMap = constant1
		EntityCommandBufferSafe spawnCommandBuffer = this.spawnCommandBuffer
		displayClass.spawnCommandBuffer = spawnCommandBuffer
		EntityCommandBufferSafe destroyCommandBuffer = this.destroyCommandBuffer
		System.Int64 local4 = 2
		displayClass.destroyCommandBuffer = destroyCommandBuffer
		displayClass.getBuffComponentFuncs = destroyCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = destroyCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = destroyCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = destroyCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = destroyCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = destroyCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = destroyCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = destroyCommandBuffer
		displayClass.getBuffComponentFuncs = local4
		displayClass.collisionWorld = destroyCommandBuffer
		displayClass.collisionWorld = 
		displayClass.collisionWorld = destroyCommandBuffer
		displayClass.collisionWorld = 
		displayClass.collisionWorld = destroyCommandBuffer
		displayClass.collisionWorld = 
		displayClass.collisionWorld = destroyCommandBuffer
		displayClass.collisionWorld = 
		displayClass.collisionWorld = destroyCommandBuffer
		displayClass.collisionWorld = 
		displayClass.collisionWorld = destroyCommandBuffer
		displayClass.collisionWorld = 
		displayClass.collisionWorld = destroyCommandBuffer
		displayClass.collisionWorld = 
		displayClass.collisionWorld = destroyCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.RespawnDelaySystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.RespawnDelaySystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.SpellTarget> runtime_spellTarget = runtimes.runtime_spellTarget
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.RespawnDelaySystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.RespawnDelaySystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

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

	Declaring Type: ProjectM.Gameplay.Systems.RespawnDelaySystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.RespawnDelaySystem_Server componentSystem, ProjectM.Gameplay.Systems.RespawnDelaySystem_Server/<>c__DisplayClass5_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(RespawnDelaySystem_Server componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass5_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.RespawnPoint> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.RespawnPoint>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_RespawnPoint_0 = constant15
		this._ComponentDataFromEntity_RespawnPoint_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity2 = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Translation_1 = constant19
		this._ComponentDataFromEntity_Translation_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> componentDataFromEntity3 = .GetComponentDataFromEntity<Unity.Transforms.Rotation>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_Rotation_2 = constant23
		this._ComponentDataFromEntity_Rotation_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TravelBuff> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.TravelBuff>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_TravelBuff_3 = constant25
		this._ComponentDataFromEntity_TravelBuff_3.m_Cache = m_Cache4
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.RespawnDelaySystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.RespawnDelaySystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.Gameplay.Systems.RunWithoutJobSystem_000015F7$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.RespawnDelaySystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.RespawnDelaySystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.RespawnDelaySystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.RespawnDelaySystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


