Type: <>c__DisplayClass_TryGetUserNetworkIdByCharacterName_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_TryGetUserNetworkIdByCharacterName_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.Network.User& user, ProjectM.Network.NetworkId& userNetworkId)
		  = user.
		  = this.
		  = this.
		  = this.

		System.Boolean boolean = this.Equals()

		if (boolean != False)
		    this.foundId = constant4
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_TryGetUserNetworkIdByCharacterName_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.UI.ClientChatSystem/<>c__DisplayClass33_0& displayClass)
		ProjectM.Network.NetworkId foundId = displayClass.foundId
		  = displayClass.
		this.foundId = foundId
		this.nameAsFixedString = constant1
		  = displayClass.
		this. = 
		  = displayClass.
		this. = constant1
		this. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_TryGetUserNetworkIdByCharacterName_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.UI.ClientChatSystem/<>c__DisplayClass33_0& displayClass)
		ProjectM.Network.NetworkId foundId = this.foundId
		  = this.
		displayClass.foundId = foundId
		displayClass.nameAsFixedString = constant1
		  = this.
		displayClass. = 
		  = this.
		displayClass. = constant1
		displayClass. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_TryGetUserNetworkIdByCharacterName_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_TryGetUserNetworkIdByCharacterName_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_TryGetUserNetworkIdByCharacterName_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_TryGetUserNetworkIdByCharacterName_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.Network.User user = runtimes.For(local5) //(Int32 i)

		    ProjectM.Network.NetworkId networkId = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody(user, networkId) //(User& user, NetworkId& userNetworkId)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_TryGetUserNetworkIdByCharacterName_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.UI.ClientChatSystem componentSystem, ProjectM.UI.ClientChatSystem/<>c__DisplayClass33_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ClientChatSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass33_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_TryGetUserNetworkIdByCharacterName_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_TryGetUserNetworkIdByCharacterName_LambdaJob0/ProjectM.UI.RunWithoutJobSystem_00000468$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_TryGetUserNetworkIdByCharacterName_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_TryGetUserNetworkIdByCharacterName_LambdaJob0 <>c__DisplayClass_TryGetUserNetworkIdByCharacterName_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_TryGetUserNetworkIdByCharacterName_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_TryGetUserNetworkIdByCharacterName_LambdaJob0>()
		return


