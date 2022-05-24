Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Create_ServerControlsPositionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Buff& buff)
		ulong local3 = 0

		System.Boolean boolean = this.HasComponent()

		if (boolean != False)

		    ProjectM.IsSpellControlled item = this.Item

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item
		    ProjectM.ModificationStructure modificationStruct = this.modificationStruct
		    Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = this.modificationStruct.ModificationReferences

		    ProjectM.ModificationId modificationId = .ApplyModification()
		    System.Int32 local14 = modificationId.Id

		    this.set_Item()
		endif
        

		.AddComponent<ProjectM.ServerControlsPositionModifications>(entity, local3) //(Entity e, T component)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Create_ServerControlsPositionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Create_ServerControlsPositionSystem/<>c__DisplayClass2_0& displayClass)
		  = displayClass.
		this.getIsSpellControlled = constant1
		Unity.Entities.BufferFromEntity`1<ProjectM.BoolModificationBuffer> getIsSpellControlledModifications = displayClass.getIsSpellControlledModifications
		this. = 
		  = displayClass.
		this.getIsSpellControlledModifications = getIsSpellControlledModifications
		this. = 
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = displayClass.modificationStruct.ModificationReferences
		ProjectM.ModificationStructure modificationStruct = displayClass.modificationStruct
		this.modificationStruct = modificationStruct
		Unity.Entities.EntityCommandBuffer commandBuffer = displayClass.commandBuffer
		this.modificationStruct.ModificationReferences = modificationReferences
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Create_ServerControlsPositionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Create_ServerControlsPositionSystem/<>c__DisplayClass2_0& displayClass)
		  = this.
		displayClass.getIsSpellControlled = constant1
		Unity.Entities.BufferFromEntity`1<ProjectM.BoolModificationBuffer> getIsSpellControlledModifications = this.getIsSpellControlledModifications
		displayClass. = 
		  = this.
		displayClass.getIsSpellControlledModifications = getIsSpellControlledModifications
		displayClass. = 
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = this.modificationStruct.ModificationReferences
		ProjectM.ModificationStructure modificationStruct = this.modificationStruct
		displayClass.modificationStruct = modificationStruct
		Unity.Entities.EntityCommandBuffer commandBuffer = this.commandBuffer
		displayClass.modificationStruct.ModificationReferences = modificationReferences
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Create_ServerControlsPositionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Create_ServerControlsPositionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Create_ServerControlsPositionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Create_ServerControlsPositionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Buff buff = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Create_ServerControlsPositionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Create_ServerControlsPositionSystem componentSystem, ProjectM.Create_ServerControlsPositionSystem/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(Create_ServerControlsPositionSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Create_ServerControlsPositionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Create_ServerControlsPositionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_000007E3$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Create_ServerControlsPositionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Create_ServerControlsPositionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Create_ServerControlsPositionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Create_ServerControlsPositionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


