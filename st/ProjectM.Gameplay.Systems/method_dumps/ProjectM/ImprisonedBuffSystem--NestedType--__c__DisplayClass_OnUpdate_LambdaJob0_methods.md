Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.ImprisonedBuffSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.ImprisonedBuff& imprisonedBuff, ProjectM.Buff& buff)

		System.Boolean boolean = .HasComponent()

		if (boolean != False)

		    ProjectM.Imprisoned item = .Item

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 != False)

		        T item2 = .Item
		        Unity.Mathematics.float2 previousCellPosition = imprisonedBuff.PreviousCellPosition
		          = .

		        System.Boolean boolean3 = .TryGetValue()

		        if (boolean3 != False)
		            imprisonedBuff.PreviousCellPosition = 
		            imprisonedBuff.PreviousCellPosition.y = 
		            ulong local12 = 0
		            System.Int32 2 = 2

		            System.Boolean boolean4 = ProjectM.BuffUtility.TrySpawnBuff()

		            if (boolean4 != False)
		            endif
                    
		            return
		        endif
                

		        ProjectM.Shared.DestroyUtility.Destroy()
		    endif
            

		    ProjectM.Shared.DestroyUtility.Destroy()



	Generated Pseudocode:

	Declaring Type: ProjectM.ImprisonedBuffSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.ImprisonedBuffSystem/<>c__DisplayClass4_0& displayClass)
		EntityCommandBufferSafe postUpdateCommandBuffer = displayClass.postUpdateCommandBuffer
		this.postUpdateCommandBuffer = postUpdateCommandBuffer
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = displayClass.prefabLookupMap
		this.prefabLookupMap = prefabLookupMap
		System.Int64 local4 = 2
		this.getBuffComponentFuncs = prefabLookupMap
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = prefabLookupMap
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = prefabLookupMap
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = prefabLookupMap
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = prefabLookupMap
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = prefabLookupMap
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = prefabLookupMap
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = prefabLookupMap
		this.getBuffComponentFuncs = local4
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ImprisonedBuffSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.ImprisonedBuffSystem/<>c__DisplayClass4_0& displayClass)
		displayClass.postUpdateCommandBuffer = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = this.prefabLookupMap
		System.Int64 local3 = 2
		displayClass.prefabLookupMap = prefabLookupMap
		displayClass.getBuffComponentFuncs = prefabLookupMap
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = prefabLookupMap
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = prefabLookupMap
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = prefabLookupMap
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = prefabLookupMap
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = prefabLookupMap
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = prefabLookupMap
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = prefabLookupMap
		displayClass.getBuffComponentFuncs = local3
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ImprisonedBuffSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.ImprisonedBuffSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ImprisonedBuffSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ImprisonedBuffSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.ImprisonedBuff imprisonedBuff = .For(local5) //(Int32 i)

		    ProjectM.Buff buff = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ImprisonedBuffSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.ImprisonedBuffSystem componentSystem, ProjectM.ImprisonedBuffSystem/<>c__DisplayClass4_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ImprisonedBuffSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass4_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Imprisoned> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Imprisoned>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Imprisoned_0 = constant13
		this._ComponentDataFromEntity_Imprisoned_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity2 = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Translation_1 = constant15
		this._ComponentDataFromEntity_Translation_1.m_Cache = m_Cache2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ImprisonedBuffSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ImprisonedBuffSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_000007A5$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ImprisonedBuffSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ImprisonedBuffSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ImprisonedBuffSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.ImprisonedBuffSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


