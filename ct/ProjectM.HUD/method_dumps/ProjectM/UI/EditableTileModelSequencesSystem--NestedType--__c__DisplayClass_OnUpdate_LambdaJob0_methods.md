Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.EditableTileModelSequencesSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.EditableTileModel& editableTileModel, ProjectM.EditableTileModel_Client& clientData)
		Unity.Entities.Entity activeEffectTarget = clientData.ActiveEffectTarget
		Unity.Entities.Entity effectTarget = clientData.EffectTarget

		System.Boolean boolean = .HasComponent(activeEffectTarget) //(Entity entity)

		if (boolean == False)
		    Unity.Entities.Entity activeEffectTarget2 = clientData.ActiveEffectTarget

		    [instruction error - managed method being called is null]

		    if (boolean != False)

		        ProjectM.UI.EditableTileModelSequencesSystem.UpdateEditTarget()
		    endif
            
		    System.Boolean isRepairing = editableTileModel.IsRepairing
		    System.Boolean isHovered = clientData.IsHovered
		    System.Boolean isEdited = editableTileModel.IsEdited
		    System.Boolean isDismantling = editableTileModel.IsDismantling

		    ProjectM.UI.EditableTileModelSequencesSystem.UpdateEditTarget()
		    clientData.ActiveEffectTarget = effectTarget
		    clientData.IsHovered = False
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.EditableTileModelSequencesSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.UI.EditableTileModelSequencesSystem/<>c__DisplayClass8_0& displayClass)
		ProjectM.UI.EditableTileModelSequencesSystem/JobParams jobParams = displayClass.jobParams
		  = displayClass.
		this.jobParams = jobParams
		Unity.Collections.NativeQueueBlockPoolData* m_QueuePool = displayClass.jobParams.ToDestroy.m_QueuePool
		this. = 
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = displayClass.jobParams.PrefabLookupMap
		this. = m_QueuePool
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> getPrefabGuid = displayClass.jobParams.GetPrefabGuid
		this. = prefabLookupMap
		Unity.Entities.LookupCache m_Cache = displayClass.jobParams.GetPrefabGuid.m_Cache
		this. = getPrefabGuid
		Unity.Entities.ComponentDataFromEntity`1<Unity.Entities.DestroyTag> getDestroyTag = displayClass.jobParams.GetDestroyTag
		this. = m_Cache
		Unity.Entities.LookupCache m_Cache2 = displayClass.jobParams.GetDestroyTag.m_Cache
		this. = getDestroyTag
		this. = m_Cache2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.EditableTileModelSequencesSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.UI.EditableTileModelSequencesSystem/<>c__DisplayClass8_0& displayClass)
		  = this.
		displayClass.jobParams = constant1
		  = this.
		displayClass. = 
		  = this.
		displayClass.jobParams.ToDestroy.m_QueuePool = constant1
		  = this.
		displayClass.jobParams.PrefabLookupMap = 
		  = this.
		displayClass.jobParams.GetPrefabGuid = constant1
		  = this.
		displayClass.jobParams.GetPrefabGuid.m_Cache = 
		  = this.
		displayClass.jobParams.GetDestroyTag = constant1
		displayClass.jobParams.GetDestroyTag.m_Cache = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.EditableTileModelSequencesSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.UI.EditableTileModelSequencesSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.EditableTileModelSequencesSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UI.EditableTileModelSequencesSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.EditableTileModel editableTileModel = .For(local5) //(Int32 i)

		    ProjectM.EditableTileModel_Client editableTileModel_Client = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.EditableTileModelSequencesSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.UI.EditableTileModelSequencesSystem componentSystem, ProjectM.UI.EditableTileModelSequencesSystem/<>c__DisplayClass8_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(EditableTileModelSequencesSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass8_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.PrefabGUID>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_PrefabGUID_0 = constant10
		this._ComponentDataFromEntity_PrefabGUID_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.EditableTileModelSequencesSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.EditableTileModelSequencesSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.UI.RunWithoutJobSystem_0000064B$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.EditableTileModelSequencesSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.EditableTileModelSequencesSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.EditableTileModelSequencesSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UI.EditableTileModelSequencesSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


