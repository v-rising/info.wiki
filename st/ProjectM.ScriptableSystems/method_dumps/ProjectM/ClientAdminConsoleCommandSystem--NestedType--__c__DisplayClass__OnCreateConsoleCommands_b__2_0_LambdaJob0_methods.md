Type: <>c__DisplayClass_<OnCreateConsoleCommands>b__2_0_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_<OnCreateConsoleCommands>b__2_0_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.User& user)
		Unity.Collections.FixedString64 characterName = user.CharacterName
		  = user.
		System.Byte byte0014 = user.CharacterName.bytes.offset0016.byte0014
		System.Byte byte00142 = user.CharacterName.bytes.offset0032.byte0014

		System.String string = .ToString()

		.AddSuggestion(string) //(String suggestion)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_<OnCreateConsoleCommands>b__2_0_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.ClientAdminConsoleCommandSystem/<>c__DisplayClass2_0& displayClass)
		this.suggestions = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_<OnCreateConsoleCommands>b__2_0_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.ClientAdminConsoleCommandSystem/<>c__DisplayClass2_0& displayClass)
		displayClass.suggestions = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_<OnCreateConsoleCommands>b__2_0_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_<OnCreateConsoleCommands>b__2_0_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_<OnCreateConsoleCommands>b__2_0_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_<OnCreateConsoleCommands>b__2_0_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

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

	Declaring Type: ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_<OnCreateConsoleCommands>b__2_0_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.ClientAdminConsoleCommandSystem componentSystem, ProjectM.ClientAdminConsoleCommandSystem/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ClientAdminConsoleCommandSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_<OnCreateConsoleCommands>b__2_0_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_<OnCreateConsoleCommands>b__2_0_LambdaJob0 <>c__DisplayClass_<OnCreateConsoleCommands>b__2_0_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_<OnCreateConsoleCommands>b__2_0_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_<OnCreateConsoleCommands>b__2_0_LambdaJob0>()
		return


