Type: <>c__DisplayClass_TryIsNameValid_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.HandleCreateCharacterEventSystem/ProjectM.<>c__DisplayClass_TryIsNameValid_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.User& user)

		if (constant1 == 0)
		      = user.

		    System.String string = this.ToString()
		    Unity.Entities.Entity userEntity = this.userEntity

		    [instruction error - managed method being called is null]

		    if (string != 0)
		        System.String characterNameString = this.characterNameString
		        System.Int32 3 = 3

		        System.Boolean boolean = string.Equals(characterNameString, 3) //(String value, StringComparison comparisonType)

		        if (boolean != False)
		        endif
                
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.HandleCreateCharacterEventSystem/ProjectM.<>c__DisplayClass_TryIsNameValid_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.HandleCreateCharacterEventSystem/<>c__DisplayClass5_0& displayClass)
		this.collision = constant1
		Unity.Entities.Entity userEntity = displayClass.userEntity
		System.String characterNameString = displayClass.characterNameString
		this.userEntity = userEntity
		this.characterNameString = characterNameString



	Generated Pseudocode:

	Declaring Type: ProjectM.HandleCreateCharacterEventSystem/ProjectM.<>c__DisplayClass_TryIsNameValid_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.HandleCreateCharacterEventSystem/<>c__DisplayClass5_0& displayClass)
		displayClass.collision = constant1
		Unity.Entities.Entity userEntity = this.userEntity
		displayClass.userEntity = userEntity
		System.String characterNameString = this.characterNameString
		displayClass.characterNameString = characterNameString



	Generated Pseudocode:

	Declaring Type: ProjectM.HandleCreateCharacterEventSystem/ProjectM.<>c__DisplayClass_TryIsNameValid_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.HandleCreateCharacterEventSystem/ProjectM.<>c__DisplayClass_TryIsNameValid_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.HandleCreateCharacterEventSystem/ProjectM.<>c__DisplayClass_TryIsNameValid_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.HandleCreateCharacterEventSystem/ProjectM.<>c__DisplayClass_TryIsNameValid_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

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

	Declaring Type: ProjectM.HandleCreateCharacterEventSystem/ProjectM.<>c__DisplayClass_TryIsNameValid_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.HandleCreateCharacterEventSystem componentSystem, ProjectM.HandleCreateCharacterEventSystem/<>c__DisplayClass5_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(HandleCreateCharacterEventSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass5_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.HandleCreateCharacterEventSystem/ProjectM.<>c__DisplayClass_TryIsNameValid_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.HandleCreateCharacterEventSystem/ProjectM.<>c__DisplayClass_TryIsNameValid_LambdaJob0 <>c__DisplayClass_TryIsNameValid_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.HandleCreateCharacterEventSystem/ProjectM.<>c__DisplayClass_TryIsNameValid_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.HandleCreateCharacterEventSystem/ProjectM.<>c__DisplayClass_TryIsNameValid_LambdaJob0>()
		return


