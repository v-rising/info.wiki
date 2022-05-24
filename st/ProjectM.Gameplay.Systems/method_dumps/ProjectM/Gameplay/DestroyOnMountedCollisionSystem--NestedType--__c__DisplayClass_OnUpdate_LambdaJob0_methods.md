Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.DestroyOnMountedCollisionSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Transforms.Translation& translation, ProjectM.MapCollision& mapCollision, ProjectM.Mounter& mounter)
		ulong local4 = 0
		ulong local5 = 0

		[instruction error - managed method being called is null]
		ulong local6 = 0

		[instruction error - managed method being called is null]

		if (local4 == 0)

		    if (mounter.CanDestroyOnCollision != local4)

		        ..ctor(64, local6) //(Int32 initialCapacity, Allocator allocator)
		          = translation.
		        System.Int32 groupIndex = this.filter.GroupIndex
		        ulong local8 = 0

		        System.Boolean boolean = ProjectM.Physics.Raycasting.OverlappingSphere()

		        System.Int32 length = .Length

		        if (length > 0)

		            T item = .Item
		              = .

		            System.Boolean boolean2 = .HasComponent()

		            if (boolean2 != False)
		                EntityCommandBufferSafe commandBuffer = this.commandBuffer

		                ProjectM.Shared.DestroyUtility.Destroy()
		            endif
                    
		            local8 += 1

		            System.Int32 length2 = .Length
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.DestroyOnMountedCollisionSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.DestroyOnMountedCollisionSystem/<>c__DisplayClass3_0& displayClass)
		  = displayClass.
		this.collisionWorld = constant1
		  = displayClass.
		this. = 
		  = displayClass.
		this. = constant1
		  = displayClass.
		this. = 
		  = displayClass.
		this. = constant1
		  = displayClass.
		this. = 
		this. = constant1
		  = displayClass.
		il2cppMethodInfo. = constant1
		il2cppMethodInfo. = 
		il2cppMethodInfo. = constant1
		il2cppMethodInfo. = 
		il2cppMethodInfo. = constant1
		il2cppMethodInfo. = 
		System.Int32 groupIndex = displayClass.filter.GroupIndex
		il2cppMethodInfo. = constant1
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this.filter.GroupIndex = groupIndex
		il2cppMethodInfo. = 
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.DestroyOnMountedCollisionSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Gameplay.DestroyOnMountedCollisionSystem/<>c__DisplayClass3_0& displayClass)
		  = this.
		displayClass.collisionWorld = constant1
		  = this.
		displayClass. = 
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
		System.Int32 groupIndex = this.filter.GroupIndex
		il2cppMethodInfo. = constant1
		EntityCommandBufferSafe commandBuffer = this.commandBuffer
		displayClass.filter.GroupIndex = groupIndex
		il2cppMethodInfo. = 
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.DestroyOnMountedCollisionSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.DestroyOnMountedCollisionSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.DestroyOnMountedCollisionSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.DestroyOnMountedCollisionSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Transforms.Translation translation = runtimes.For(local5) //(Int32 i)

		    ProjectM.MapCollision mapCollision = .For(local5) //(Int32 i)

		    ProjectM.Mounter mounter = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.DestroyOnMountedCollisionSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.DestroyOnMountedCollisionSystem componentSystem, ProjectM.Gameplay.DestroyOnMountedCollisionSystem/<>c__DisplayClass3_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(DestroyOnMountedCollisionSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass3_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Gameplay.DestroyOnMountedCollision> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Gameplay.DestroyOnMountedCollision>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_DestroyOnMountedCollision_0 = constant10
		this._ComponentDataFromEntity_DestroyOnMountedCollision_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.DestroyOnMountedCollisionSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.DestroyOnMountedCollisionSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.Gameplay.RunWithoutJobSystem_00000FD8$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.DestroyOnMountedCollisionSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.DestroyOnMountedCollisionSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.DestroyOnMountedCollisionSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.DestroyOnMountedCollisionSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


