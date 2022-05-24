Type: <>c__DisplayClass_UpdateFilteredNames


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_UpdateFilteredNames
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.UserClient& userClient, ProjectM.Network.User& user)

		System.Boolean boolean = Unity.Collections.FixedString64.op_Inequality()

		if (boolean != False)

		    System.String string = .ToString()

		    System.String string2 = this.FilterText()
		    ulong local12 = 0

		    ..ctor(string2) //(String source)
		    userClient.FilteredCharacterName = local12
		    userClient. = local12
		    userClient.FilteredCharacterName.bytes.offset0016.byte0014 = local12
		    userClient.FilteredCharacterName.bytes.offset0032.byte0014 = local12
		    userClient.CharacterName = local12
		    userClient. = local12
		    userClient. = 
		    userClient. = 
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_UpdateFilteredNames
	System.Void ReadFromDisplayClass(ProjectM.UI.ClientChatSystem/<>c__DisplayClass24_0 displayClass)
		ProjectM.UI.TextFilterer textFilterer = displayClass.textFilterer
		this.textFilterer = textFilterer
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_UpdateFilteredNames
	System.Void WriteToDisplayClass(ProjectM.UI.ClientChatSystem/<>c__DisplayClass24_0 displayClass)
		displayClass.textFilterer = constant2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_UpdateFilteredNames
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_UpdateFilteredNames/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_UpdateFilteredNames
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_UpdateFilteredNames/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Network.UserClient userClient = .For(local5) //(Int32 i)

		    ProjectM.Network.User user = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_UpdateFilteredNames
	System.Void ScheduleTimeInitialize(ProjectM.UI.ClientChatSystem componentSystem, ProjectM.UI.ClientChatSystem/<>c__DisplayClass24_0 displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ClientChatSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass24_0 displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_UpdateFilteredNames
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_UpdateFilteredNames <>c__DisplayClass_UpdateFilteredNames = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_UpdateFilteredNames>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_UpdateFilteredNames>()
		return


