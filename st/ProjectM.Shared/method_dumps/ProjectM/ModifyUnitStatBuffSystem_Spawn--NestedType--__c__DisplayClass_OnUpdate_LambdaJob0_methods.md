Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyUnitStatBuffSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<ProjectM.ModifyUnitStatBuff_DOTS>& statModifications, ProjectM.Buff& buff)
		ulong local4 = 0

		System.Boolean boolean = this.HasComponent()

		if (boolean == False)
		    ulong local6 = 0

		    System.Int32 length = statModifications.Length

		    if (length > 0)

		        T item = .Item
		        Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = this.modificationStruct.ModificationReferences
		        ProjectM.ModificationStructure modificationStruct = this.modificationStruct

		        .Apply()

		        statModifications.set_Item()
		        local6 += 1

		        System.Int32 length2 = statModifications.Length
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyUnitStatBuffSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.ModifyUnitStatBuffSystem_Spawn/<>c__DisplayClass2_0& displayClass)
		  = displayClass.
		this.servantPowers = constant1
		this. = 
		this.modifyUnitStats = constant1
		this.modifyUnitStats = 
		this.modifyUnitStats = constant1
		this.modifyUnitStats = 
		this.modifyUnitStats = constant1
		this.modifyUnitStats = 
		this.modifyUnitStats = constant1
		this.modifyUnitStats = 
		this.modifyUnitStats = constant1
		this.modifyUnitStats = 
		this.modifyUnitStats = constant1
		this.modifyUnitStats = 
		this.modifyUnitStats = constant1
		this.modifyUnitStats = 
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = displayClass.modificationStruct.ModificationReferences
		this.modifyUnitStats = constant1
		ProjectM.ModificationStructure modificationStruct = displayClass.modificationStruct
		this.modificationStruct = modificationStruct
		this.modificationStruct.ModificationReferences = modificationReferences
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyUnitStatBuffSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.ModifyUnitStatBuffSystem_Spawn/<>c__DisplayClass2_0& displayClass)
		  = this.
		displayClass.servantPowers = constant1
		displayClass. = 
		displayClass.modifyUnitStats = constant1
		displayClass.modifyUnitStats = 
		displayClass.modifyUnitStats = constant1
		displayClass.modifyUnitStats = 
		displayClass.modifyUnitStats = constant1
		displayClass.modifyUnitStats = 
		displayClass.modifyUnitStats = constant1
		displayClass.modifyUnitStats = 
		displayClass.modifyUnitStats = constant1
		displayClass.modifyUnitStats = 
		displayClass.modifyUnitStats = constant1
		displayClass.modifyUnitStats = 
		displayClass.modifyUnitStats = constant1
		displayClass.modifyUnitStats = 
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = this.modificationStruct.ModificationReferences
		displayClass.modifyUnitStats = constant1
		ProjectM.ModificationStructure modificationStruct = this.modificationStruct
		displayClass.modificationStruct = modificationStruct
		displayClass.modificationStruct.ModificationReferences = modificationReferences
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyUnitStatBuffSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.ModifyUnitStatBuffSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyUnitStatBuffSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ModifyUnitStatBuffSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)
		ulong local3 = 0

		System.Int32 count = chunk.Count
		ulong local6 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local6) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    ProjectM.Buff buff = .For(local6) //(Int32 i)
		    local6 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyUnitStatBuffSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.ModifyUnitStatBuffSystem_Spawn componentSystem, ProjectM.ModifyUnitStatBuffSystem_Spawn/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ModifyUnitStatBuffSystem_Spawn componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyUnitStatBuffSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ModifyUnitStatBuffSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_000007E6$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyUnitStatBuffSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ModifyUnitStatBuffSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ModifyUnitStatBuffSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.ModifyUnitStatBuffSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


