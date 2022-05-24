Type: <>c__DisplayClass_SuggestCharacterNames_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_SuggestCharacterNames_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.Network.User& user)

		if (constant4 != 0)
		    ProjectM.NetworkedEntity localCharacter = user.LocalCharacter
		    System.UInt64 platformId = user.PlatformId
		      = user.
		    System.Byte byte0002 = user.CharacterName.bytes.offset0016.byte0002
		    System.Byte byte00022 = user.CharacterName.bytes.offset0032.byte0002
		    System.Byte byte0050 = user.CharacterName.bytes.byte0050
		      = user.

		    System.Boolean boolean = .Invoke()

		    if (boolean == False)
                goto INSN_182A60D4D
            endif
		endif
        
		Unity.Collections.FixedString64 characterName = user.CharacterName
		Engine.Console.ArgumentSuggestionCollection suggestionCollection = this.suggestionCollection
		  = user.
		System.Byte byte0014 = user.CharacterName.bytes.offset0016.byte0014
		System.Byte byte00142 = user.CharacterName.bytes.offset0032.byte0014

		System.String string = .ToString()

		suggestionCollection.AddSuggestion(string) //(String suggestion)

		INSN_182A60D4D:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_SuggestCharacterNames_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.ClientAdminConsoleCommandSystem/<>c__DisplayClass9_0& displayClass)
		this.filter = constant1
		Engine.Console.ArgumentSuggestionCollection suggestionCollection = displayClass.suggestionCollection
		this.suggestionCollection = suggestionCollection



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_SuggestCharacterNames_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.ClientAdminConsoleCommandSystem/<>c__DisplayClass9_0& displayClass)
		displayClass.filter = constant1
		Engine.Console.ArgumentSuggestionCollection suggestionCollection = this.suggestionCollection
		displayClass.suggestionCollection = suggestionCollection



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_SuggestCharacterNames_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_SuggestCharacterNames_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_SuggestCharacterNames_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_SuggestCharacterNames_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.Network.User user = runtimes.For(local5) //(Int32 i)

		    this.OriginalLambdaBody(user) //(User& user)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_SuggestCharacterNames_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.ClientAdminConsoleCommandSystem componentSystem, ProjectM.ClientAdminConsoleCommandSystem/<>c__DisplayClass9_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ClientAdminConsoleCommandSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass9_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_SuggestCharacterNames_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_SuggestCharacterNames_LambdaJob0 <>c__DisplayClass_SuggestCharacterNames_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_SuggestCharacterNames_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_SuggestCharacterNames_LambdaJob0>()
		return


