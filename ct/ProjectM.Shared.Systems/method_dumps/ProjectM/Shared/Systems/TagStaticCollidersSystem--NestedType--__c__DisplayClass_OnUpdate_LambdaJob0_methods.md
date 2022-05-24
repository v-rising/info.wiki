Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.TagStaticCollidersSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Physics.PhysicsCollider& collider)
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Tiles.StaticTileModel> getStaticTileModel = this.getStaticTileModel
		Unity.Entities.LookupCache m_Cache = this.getStaticTileModel.m_Cache
		  = this.

		System.Boolean boolean = ProjectM.Shared.Systems.TagStaticCollidersSystem.CheckIfStaticHierarchy()

		if (boolean != False)

		    .AddComponent<ProjectM.Shared.StaticPhysicsCollider>(entity) //(Entity e)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.TagStaticCollidersSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Shared.Systems.TagStaticCollidersSystem/<>c__DisplayClass1_0& displayClass)
		  = displayClass.
		this.getParent = constant1
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Tiles.StaticTileModel> getStaticTileModel = displayClass.getStaticTileModel
		this. = 
		Unity.Entities.LookupCache m_Cache = displayClass.getStaticTileModel.m_Cache
		this.getStaticTileModel = getStaticTileModel
		Unity.Entities.EntityCommandBuffer entityCommandBuffer = displayClass.entityCommandBuffer
		this.getStaticTileModel.m_Cache = m_Cache
		this.entityCommandBuffer = entityCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.TagStaticCollidersSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Shared.Systems.TagStaticCollidersSystem/<>c__DisplayClass1_0& displayClass)
		  = this.
		displayClass.getParent = constant1
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Tiles.StaticTileModel> getStaticTileModel = this.getStaticTileModel
		displayClass. = 
		Unity.Entities.LookupCache m_Cache = this.getStaticTileModel.m_Cache
		displayClass.getStaticTileModel = getStaticTileModel
		Unity.Entities.EntityCommandBuffer entityCommandBuffer = this.entityCommandBuffer
		displayClass.getStaticTileModel.m_Cache = m_Cache
		displayClass.entityCommandBuffer = entityCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.TagStaticCollidersSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/Runtime runtime = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime2 = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)
		this._runtimes = runtime

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.TagStaticCollidersSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Shared.Systems.TagStaticCollidersSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    Unity.Physics.PhysicsCollider physicsCollider = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.TagStaticCollidersSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Shared.Systems.TagStaticCollidersSystem componentSystem, ProjectM.Shared.Systems.TagStaticCollidersSystem/<>c__DisplayClass1_0& displayClass)

		.ScheduleTimeInitialize(componentSystem, True) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)

		.ScheduleTimeInitialize(componentSystem, True) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass1_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.TagStaticCollidersSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Shared.Systems.TagStaticCollidersSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.Shared.Systems.RunWithoutJobSystem_000001D4$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.TagStaticCollidersSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Shared.Systems.TagStaticCollidersSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Shared.Systems.TagStaticCollidersSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Shared.Systems.TagStaticCollidersSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


