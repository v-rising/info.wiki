Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.AiDynamicCollisionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Transforms.Translation& translation, ProjectM.DynamicCollision& dynamicCollision)
		ProjectM.ModifiableBool isActive = dynamicCollision.IsActive

		System.Boolean boolean = ProjectM.ModifiableBool.op_Implicit(isActive) //(ModifiableBool e)

		if (boolean != False)

		    ProjectM.CollisionRadius item = this.Item
		      = this.
		    Unity.Entities.ComponentDataFromEntity`1<ProjectM.DynamicCollision> getDynamicCollision = this.getDynamicCollision
		    Unity.Entities.LookupCache m_Cache = this.getDynamicCollision.m_Cache
		    Unity.Entities.ComponentDataFromEntity`1<ProjectM.PlayerCharacter> getPlayerCharacter = this.getPlayerCharacter
		    Unity.Entities.LookupCache m_Cache2 = this.getPlayerCharacter.m_Cache
		    Unity.Collections.NativeList`1<ProjectM.CastResult> castResults = this.castResults

		    ProjectM.Network.CommandUtility.ResolveDynamicCollision()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiDynamicCollisionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.AiDynamicCollisionSystem/<>c__DisplayClass4_0& displayClass)
		System.Single deltaTime = displayClass.deltaTime
		  = displayClass.
		this.deltaTime = deltaTime
		this.getCollisionRadius = constant1
		ProjectM.CollisionDetection collisionDetection = displayClass.collisionDetection
		this. = 
		Unity.Entities.LookupCache m_Cache = displayClass.getDynamicCollision.m_Cache
		this.collisionDetection = collisionDetection
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.DynamicCollision> getDynamicCollision = displayClass.getDynamicCollision
		this.getDynamicCollision = getDynamicCollision
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PlayerCharacter> getPlayerCharacter = displayClass.getPlayerCharacter
		this.getDynamicCollision.m_Cache = m_Cache
		Unity.Entities.LookupCache m_Cache2 = displayClass.getPlayerCharacter.m_Cache
		this.getPlayerCharacter = getPlayerCharacter
		Unity.Collections.NativeList`1<ProjectM.CastResult> castResults = displayClass.castResults
		this.getPlayerCharacter.m_Cache = m_Cache2
		this.castResults = castResults
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiDynamicCollisionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.AiDynamicCollisionSystem/<>c__DisplayClass4_0& displayClass)
		System.Single deltaTime = this.deltaTime
		  = this.
		displayClass.deltaTime = deltaTime
		displayClass.getCollisionRadius = constant1
		ProjectM.CollisionDetection collisionDetection = this.collisionDetection
		displayClass. = 
		Unity.Entities.LookupCache m_Cache = this.getDynamicCollision.m_Cache
		displayClass.collisionDetection = collisionDetection
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.DynamicCollision> getDynamicCollision = this.getDynamicCollision
		displayClass.getDynamicCollision = getDynamicCollision
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PlayerCharacter> getPlayerCharacter = this.getPlayerCharacter
		displayClass.getDynamicCollision.m_Cache = m_Cache
		Unity.Entities.LookupCache m_Cache2 = this.getPlayerCharacter.m_Cache
		displayClass.getPlayerCharacter = getPlayerCharacter
		Unity.Collections.NativeList`1<ProjectM.CastResult> castResults = this.castResults
		displayClass.getPlayerCharacter.m_Cache = m_Cache2
		displayClass.castResults = castResults
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiDynamicCollisionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.AiDynamicCollisionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiDynamicCollisionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.AiDynamicCollisionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    ProjectM.DynamicCollision dynamicCollision = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiDynamicCollisionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.AiDynamicCollisionSystem componentSystem, ProjectM.AiDynamicCollisionSystem/<>c__DisplayClass4_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(AiDynamicCollisionSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass4_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiDynamicCollisionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AiDynamicCollisionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_000014A7$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiDynamicCollisionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AiDynamicCollisionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.AiDynamicCollisionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.AiDynamicCollisionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


