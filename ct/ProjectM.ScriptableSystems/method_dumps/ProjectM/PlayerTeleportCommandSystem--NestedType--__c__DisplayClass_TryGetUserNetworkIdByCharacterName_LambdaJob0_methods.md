Type: <>c__DisplayClass_TryGetUserNetworkIdByCharacterName_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerTeleportCommandSystem/ProjectM.<>c__DisplayClass_TryGetUserNetworkIdByCharacterName_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.User& user)

		if (constant4 == 0)
		    Unity.Collections.FixedString64 characterName = user.CharacterName
		    System.String characterName2 = this.characterName
		      = user.
		    System.Byte byte0014 = user.CharacterName.bytes.offset0016.byte0014
		    System.Byte byte00142 = user.CharacterName.bytes.offset0032.byte0014

		    System.Boolean boolean = .Equals(characterName2) //(String other)

		    if (boolean != False)
		        ProjectM.PlayerTeleportCommandSystem <>4__this = this.<>4__this

		        Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		        ProjectM.Network.NetworkId componentData = .GetComponentData<ProjectM.Network.NetworkId>(entity) //(Entity entity)
		        this.networkId = componentData
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerTeleportCommandSystem/ProjectM.<>c__DisplayClass_TryGetUserNetworkIdByCharacterName_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.PlayerTeleportCommandSystem/<>c__DisplayClass14_0& displayClass)
		this.found = constant1
		System.String characterName = displayClass.characterName
		this.characterName = characterName
		ProjectM.PlayerTeleportCommandSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		ProjectM.Network.NetworkId networkId = displayClass.networkId
		this.networkId = networkId
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerTeleportCommandSystem/ProjectM.<>c__DisplayClass_TryGetUserNetworkIdByCharacterName_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.PlayerTeleportCommandSystem/<>c__DisplayClass14_0& displayClass)
		displayClass.found = constant1
		System.String characterName = this.characterName
		displayClass.characterName = characterName
		ProjectM.PlayerTeleportCommandSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this
		ProjectM.Network.NetworkId networkId = this.networkId
		displayClass.networkId = networkId
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerTeleportCommandSystem/ProjectM.<>c__DisplayClass_TryGetUserNetworkIdByCharacterName_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/Runtime runtime = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime2 = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)
		this._runtimes = runtime

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerTeleportCommandSystem/ProjectM.<>c__DisplayClass_TryGetUserNetworkIdByCharacterName_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.PlayerTeleportCommandSystem/ProjectM.<>c__DisplayClass_TryGetUserNetworkIdByCharacterName_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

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

	Declaring Type: ProjectM.PlayerTeleportCommandSystem/ProjectM.<>c__DisplayClass_TryGetUserNetworkIdByCharacterName_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.PlayerTeleportCommandSystem componentSystem, ProjectM.PlayerTeleportCommandSystem/<>c__DisplayClass14_0& displayClass)

		.ScheduleTimeInitialize(componentSystem, True) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)

		.ScheduleTimeInitialize(componentSystem, True) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass14_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerTeleportCommandSystem/ProjectM.<>c__DisplayClass_TryGetUserNetworkIdByCharacterName_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.PlayerTeleportCommandSystem/ProjectM.<>c__DisplayClass_TryGetUserNetworkIdByCharacterName_LambdaJob0 <>c__DisplayClass_TryGetUserNetworkIdByCharacterName_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.PlayerTeleportCommandSystem/ProjectM.<>c__DisplayClass_TryGetUserNetworkIdByCharacterName_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.PlayerTeleportCommandSystem/ProjectM.<>c__DisplayClass_TryGetUserNetworkIdByCharacterName_LambdaJob0>()
		return


