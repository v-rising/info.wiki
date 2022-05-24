Type: <>c__DisplayClass_<OnCreateConsoleCommands>b__6_1_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerTeleportCommandSystem/ProjectM.<>c__DisplayClass_<OnCreateConsoleCommands>b__6_1_LambdaJob0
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

	Declaring Type: ProjectM.PlayerTeleportCommandSystem/ProjectM.<>c__DisplayClass_<OnCreateConsoleCommands>b__6_1_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.PlayerTeleportCommandSystem/<>c__DisplayClass6_1& displayClass)
		this.suggestions = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerTeleportCommandSystem/ProjectM.<>c__DisplayClass_<OnCreateConsoleCommands>b__6_1_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.PlayerTeleportCommandSystem/<>c__DisplayClass6_1& displayClass)
		displayClass.suggestions = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerTeleportCommandSystem/ProjectM.<>c__DisplayClass_<OnCreateConsoleCommands>b__6_1_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/Runtime runtime = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime2 = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)
		this._runtimes = runtime

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerTeleportCommandSystem/ProjectM.<>c__DisplayClass_<OnCreateConsoleCommands>b__6_1_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.PlayerTeleportCommandSystem/ProjectM.<>c__DisplayClass_<OnCreateConsoleCommands>b__6_1_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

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

	Declaring Type: ProjectM.PlayerTeleportCommandSystem/ProjectM.<>c__DisplayClass_<OnCreateConsoleCommands>b__6_1_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.PlayerTeleportCommandSystem componentSystem, ProjectM.PlayerTeleportCommandSystem/<>c__DisplayClass6_1& displayClass)

		.ScheduleTimeInitialize(componentSystem, True) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)

		.ScheduleTimeInitialize(componentSystem, True) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass6_1& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerTeleportCommandSystem/ProjectM.<>c__DisplayClass_<OnCreateConsoleCommands>b__6_1_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.PlayerTeleportCommandSystem/ProjectM.<>c__DisplayClass_<OnCreateConsoleCommands>b__6_1_LambdaJob0 <>c__DisplayClass_<OnCreateConsoleCommands>b__6_1_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.PlayerTeleportCommandSystem/ProjectM.<>c__DisplayClass_<OnCreateConsoleCommands>b__6_1_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.PlayerTeleportCommandSystem/ProjectM.<>c__DisplayClass_<OnCreateConsoleCommands>b__6_1_LambdaJob0>()
		return


