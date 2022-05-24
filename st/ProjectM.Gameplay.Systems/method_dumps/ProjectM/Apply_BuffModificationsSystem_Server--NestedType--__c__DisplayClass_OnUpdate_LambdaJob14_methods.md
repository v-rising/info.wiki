Type: <>c__DisplayClass_OnUpdate_LambdaJob14


	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob14
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Buff& buff)
		ulong local3 = 0

		System.Boolean boolean = this.HasComponent()

		if (boolean == False)

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 == False)
                goto INSN_18075BE61
            endif

		    ProjectM.PrefabGUID item = .Item

		    System.String string = System.String.Format("Attempting to prevent disabling on an entity that does not have that support. Target: {0}", item) //(String format, Object arg0)

		    UnityEngine.Debug.LogWarning(string) //(Object message)
		else

		    ProjectM.CanPreventDisableWhenNoPlayersInRange item2 = this.Item
		    ProjectM.ModificationStructure modificationStruct = this.modificationStruct
		    Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = this.modificationStruct.ModificationReferences

		    Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		    ProjectM.ModificationId modificationId = .ApplyModification()
		    System.Int32 local20 = modificationId.Id

		    this.set_Item()
		endif
        

		.AddComponent<ProjectM.PreventDisableBuffModifications>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob14
	System.Void ReadFromDisplayClass(ProjectM.Apply_BuffModificationsSystem_Server/<>c__DisplayClass2_0& displayClass)
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CanPreventDisableWhenNoPlayersInRange> getCanPreventDisableWhenNoPlayersInRange = displayClass.getCanPreventDisableWhenNoPlayersInRange
		Unity.Entities.LookupCache m_Cache = displayClass.getCanPreventDisableWhenNoPlayersInRange.m_Cache
		this.getCanPreventDisableWhenNoPlayersInRange = getCanPreventDisableWhenNoPlayersInRange
		ProjectM.ModificationStructure modificationStruct = displayClass.modificationStruct
		this. = m_Cache
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = displayClass.modificationStruct.ModificationReferences
		this.modificationStruct = modificationStruct
		Unity.Entities.BufferFromEntity`1<ProjectM.BoolModificationBuffer> getBoolModifications = displayClass.getBoolModifications
		this.modificationStruct.ModificationReferences = modificationReferences
		  = displayClass.
		this.getBoolModifications = getBoolModifications
		this. = modificationReferences
		Unity.Entities.LookupCache m_Cache2 = displayClass.getPrefabGUID.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> getPrefabGUID = displayClass.getPrefabGUID
		this.getPrefabGUID = getPrefabGUID
		Unity.Entities.EntityCommandBuffer commandBuffer = displayClass.commandBuffer
		this.getPrefabGUID.m_Cache = m_Cache2
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob14
	System.Void WriteToDisplayClass(ProjectM.Apply_BuffModificationsSystem_Server/<>c__DisplayClass2_0& displayClass)
		  = this.
		displayClass.getCanPreventDisableWhenNoPlayersInRange = constant1
		ProjectM.ModificationStructure modificationStruct = this.modificationStruct
		displayClass.getCanPreventDisableWhenNoPlayersInRange.m_Cache = 
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = this.modificationStruct.ModificationReferences
		displayClass.modificationStruct = modificationStruct
		Unity.Entities.BufferFromEntity`1<ProjectM.BoolModificationBuffer> getBoolModifications = this.getBoolModifications
		displayClass.modificationStruct.ModificationReferences = modificationReferences
		  = this.
		displayClass.getBoolModifications = getBoolModifications
		displayClass. = modificationReferences
		Unity.Entities.LookupCache m_Cache = this.getPrefabGUID.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> getPrefabGUID = this.getPrefabGUID
		displayClass.getPrefabGUID = getPrefabGUID
		Unity.Entities.EntityCommandBuffer commandBuffer = this.commandBuffer
		displayClass.getPrefabGUID.m_Cache = m_Cache
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob14
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob14/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob14
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob14/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Buff buff = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob14
	System.Void ScheduleTimeInitialize(ProjectM.Apply_BuffModificationsSystem_Server componentSystem, ProjectM.Apply_BuffModificationsSystem_Server/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(Apply_BuffModificationsSystem_Server componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob14
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob14/ProjectM.RunWithoutJobSystem_0000094D$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob14
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob14 <>c__DisplayClass_OnUpdate_LambdaJob14 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob14>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob14>()
		return


