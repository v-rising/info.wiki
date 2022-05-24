Type: <>c__DisplayClass_<OnCreateConsoleCommands>b__1_0_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_<OnCreateConsoleCommands>b__1_0_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.User& user)
		Unity.Collections.FixedString64 characterName = user.CharacterName
		  = user.
		System.Byte byte0014 = user.CharacterName.bytes.offset0016.byte0014
		System.Byte byte00142 = user.CharacterName.bytes.offset0032.byte0014

		System.String string = .ToString()

		System.String string2 = System.String.Concat(""user:", string, """) //(String str0, String str1, String str2)

		.AddSuggestion(string2) //(String suggestion)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_<OnCreateConsoleCommands>b__1_0_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.ClientConsoleCommandSystem/<>c__DisplayClass1_0& displayClass)
		this.suggestions = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_<OnCreateConsoleCommands>b__1_0_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.ClientConsoleCommandSystem/<>c__DisplayClass1_0& displayClass)
		displayClass.suggestions = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_<OnCreateConsoleCommands>b__1_0_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_<OnCreateConsoleCommands>b__1_0_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_<OnCreateConsoleCommands>b__1_0_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_<OnCreateConsoleCommands>b__1_0_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Network.User user = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_<OnCreateConsoleCommands>b__1_0_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.ClientConsoleCommandSystem componentSystem, ProjectM.ClientConsoleCommandSystem/<>c__DisplayClass1_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ClientConsoleCommandSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass1_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_<OnCreateConsoleCommands>b__1_0_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_<OnCreateConsoleCommands>b__1_0_LambdaJob0 <>c__DisplayClass_<OnCreateConsoleCommands>b__1_0_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_<OnCreateConsoleCommands>b__1_0_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_<OnCreateConsoleCommands>b__1_0_LambdaJob0>()
		return


