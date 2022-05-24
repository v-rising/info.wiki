Type: <>c__DisplayClass_SetName


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_SetName
	System.Void OriginalLambdaBody(ProjectM.CharacterHUD& characterHud, ProjectM.ControlledBy& controlledBy, ProjectM.CheckOnScreen& checkOnScreen)

		if (checkOnScreen.IsOnScreen != False)

		    System.Boolean boolean = this.HasComponent()

		    if (boolean != False)

		        T item = .Item
		          = .
		          = .
		          = .
		          = .
		        characterHud.Name = 
		        characterHud. = 
		        characterHud.Name.bytes.offset0016.byte0014 = 
		        characterHud.Name.bytes.offset0032.byte0014 = 
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_SetName
	System.Void ReadFromDisplayClass(ProjectM.UI.CharacterHUDBinderSystem/<>c__DisplayClass17_0& displayClass)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_SetName
	System.Void WriteToDisplayClass(ProjectM.UI.CharacterHUDBinderSystem/<>c__DisplayClass17_0& displayClass)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_SetName
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_SetName/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_SetName
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_SetName/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.CharacterHUD characterHUD = runtimes.For(local5) //(Int32 i)

		    ProjectM.ControlledBy controlledBy = .For(local5) //(Int32 i)

		    ProjectM.CheckOnScreen checkOnScreen = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_SetName
	System.Void ScheduleTimeInitialize(ProjectM.UI.CharacterHUDBinderSystem componentSystem, ProjectM.UI.CharacterHUDBinderSystem/<>c__DisplayClass17_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(CharacterHUDBinderSystem componentSystem)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.UserClient> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Network.UserClient>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_UserClient_0 = constant10
		this. = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_SetName
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_SetName/ProjectM.UI.RunWithoutJobSystem_00000383$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_SetName
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_SetName <>c__DisplayClass_SetName = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_SetName>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_SetName>()
		return


