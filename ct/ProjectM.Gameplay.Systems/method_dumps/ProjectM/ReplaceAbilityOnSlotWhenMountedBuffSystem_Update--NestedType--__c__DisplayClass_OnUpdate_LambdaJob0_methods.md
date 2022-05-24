Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceAbilityOnSlotWhenMountedBuffSystem_Update/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<ProjectM.ReplaceAbilityOnSlotWhenMountedBuffElement>& replaceBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.ReplaceAbilityOnSlotWhenMountedBuffModificationElement>& modificationBuffer, ProjectM.Buff& buff)

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean == False)

		    ProjectM.ServantPower item = .Item
		    ulong local7 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    System.Int32 length = modificationBuffer.Length

		    if (length > 0)

		        System.Int32 length2 = .Length

		        if (length2 == 0)

		            this.Add()
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceAbilityOnSlotWhenMountedBuffSystem_Update/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.ReplaceAbilityOnSlotWhenMountedBuffSystem_Update/<>c__DisplayClass6_0& displayClass)
		Unity.Collections.NativeList`1<ProjectM.ReplaceAbilityOnSlotWhenMountedBuff_Shared/ToModifyData> toAdd = displayClass.toAdd
		this.toAdd = toAdd
		Unity.Collections.NativeList`1<ProjectM.ReplaceAbilityOnSlotWhenMountedBuff_Shared/ToModifyData> toRemove = displayClass.toRemove
		this.toRemove = toRemove
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceAbilityOnSlotWhenMountedBuffSystem_Update/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.ReplaceAbilityOnSlotWhenMountedBuffSystem_Update/<>c__DisplayClass6_0& displayClass)
		displayClass.toAdd = constant1
		Unity.Collections.NativeList`1<ProjectM.ReplaceAbilityOnSlotWhenMountedBuff_Shared/ToModifyData> toRemove = this.toRemove
		displayClass.toRemove = toRemove
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceAbilityOnSlotWhenMountedBuffSystem_Update/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.ReplaceAbilityOnSlotWhenMountedBuffSystem_Update/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_DynamicBuffer`1/Runtime<ProjectM.ReplaceAbilityOnSlotWhenMountedBuffModificationElement> runtime_modificationBuffer = runtimes.runtime_modificationBuffer
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceAbilityOnSlotWhenMountedBuffSystem_Update/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ReplaceAbilityOnSlotWhenMountedBuffSystem_Update/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)
		ulong local3 = 0

		System.Int32 count = chunk.Count
		ulong local6 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local6) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer2 = .For()

		    ProjectM.Buff buff = .For(local6) //(Int32 i)
		    local6 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceAbilityOnSlotWhenMountedBuffSystem_Update/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.ReplaceAbilityOnSlotWhenMountedBuffSystem_Update componentSystem, ProjectM.ReplaceAbilityOnSlotWhenMountedBuffSystem_Update/<>c__DisplayClass6_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ReplaceAbilityOnSlotWhenMountedBuffSystem_Update componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass6_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ServantPower> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.ServantPower>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_ServantPower_0 = constant13
		this._ComponentDataFromEntity_ServantPower_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Mounter> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Mounter>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Mounter_1 = constant15
		this._ComponentDataFromEntity_Mounter_1.m_Cache = m_Cache2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceAbilityOnSlotWhenMountedBuffSystem_Update/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ReplaceAbilityOnSlotWhenMountedBuffSystem_Update/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_00000D22$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceAbilityOnSlotWhenMountedBuffSystem_Update/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ReplaceAbilityOnSlotWhenMountedBuffSystem_Update/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ReplaceAbilityOnSlotWhenMountedBuffSystem_Update/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.ReplaceAbilityOnSlotWhenMountedBuffSystem_Update/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


