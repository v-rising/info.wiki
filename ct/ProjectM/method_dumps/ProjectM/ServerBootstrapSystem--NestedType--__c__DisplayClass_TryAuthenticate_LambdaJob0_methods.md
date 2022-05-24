Type: <>c__DisplayClass_TryAuthenticate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_TryAuthenticate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.User& userData)

		if (userData.PlatformId == constant1)
		    this.jobUserEntity = entity
		    ProjectM.NetworkedEntity localCharacter = userData.LocalCharacter
		    this.userIndex = constant2
		    this.localUser = constant3
		    System.UInt64 platformId = userData.PlatformId
		    this.localUser.LocalCharacter = localCharacter
		      = userData.
		    this.localUser.PlatformId = platformId
		    System.Byte byte0002 = userData.CharacterName.bytes.offset0016.byte0002
		    this. = localCharacter
		    System.Byte byte00022 = userData.CharacterName.bytes.offset0032.byte0002
		    this.localUser.CharacterName.bytes.offset0016.byte0002 = byte0002
		    System.Byte byte0050 = userData.CharacterName.bytes.byte0050
		    this.localUser.CharacterName.bytes.offset0032.byte0002 = byte00022
		      = userData.
		    this.localUser.CharacterName.bytes.byte0050 = byte0050
		    this. = byte00022
		endif
        

		if (constant1 <= this.nextId)
            goto INSN_181BEA287
        endif
		this.nextId = constant1

		INSN_181BEA287:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_TryAuthenticate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.ServerBootstrapSystem/<>c__DisplayClass107_0& displayClass)
		ProjectM.Network.User localUser = displayClass.localUser
		ProjectM.NetworkedEntity localCharacter = displayClass.localUser.LocalCharacter
		this.platformId = constant1
		Unity.Entities.Entity jobUserEntity = displayClass.jobUserEntity
		this.localUser = localUser
		this.jobUserEntity = jobUserEntity
		System.UInt64 platformId = displayClass.localUser.PlatformId
		System.Int32 userIndex = displayClass.userIndex
		this.localUser.LocalCharacter = localCharacter
		this.userIndex = userIndex
		  = displayClass.
		System.Int32 nextId = displayClass.nextId
		this.localUser.PlatformId = platformId
		this.nextId = nextId
		System.Byte byte0002 = displayClass.localUser.CharacterName.bytes.offset0016.byte0002
		System.Int32 numOfUsers = displayClass.numOfUsers
		this. = localCharacter
		this.numOfUsers = numOfUsers
		System.Byte byte00022 = displayClass.localUser.CharacterName.bytes.offset0032.byte0002
		this.localUser.CharacterName.bytes.offset0016.byte0002 = byte0002
		System.Byte byte0050 = displayClass.localUser.CharacterName.bytes.byte0050
		this.localUser.CharacterName.bytes.offset0032.byte0002 = byte00022
		  = displayClass.
		this.localUser.CharacterName.bytes.byte0050 = byte0050
		this. = byte00022
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_TryAuthenticate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.ServerBootstrapSystem/<>c__DisplayClass107_0& displayClass)
		ProjectM.Network.User localUser = this.localUser
		ProjectM.NetworkedEntity localCharacter = this.localUser.LocalCharacter
		displayClass.platformId = constant1
		Unity.Entities.Entity jobUserEntity = this.jobUserEntity
		displayClass.localUser = localUser
		displayClass.jobUserEntity = jobUserEntity
		System.UInt64 platformId = this.localUser.PlatformId
		System.Int32 userIndex = this.userIndex
		displayClass.localUser.LocalCharacter = localCharacter
		displayClass.userIndex = userIndex
		  = this.
		System.Int32 nextId = this.nextId
		displayClass.localUser.PlatformId = platformId
		displayClass.nextId = nextId
		System.Byte byte0002 = this.localUser.CharacterName.bytes.offset0016.byte0002
		System.Int32 numOfUsers = this.numOfUsers
		displayClass. = localCharacter
		displayClass.numOfUsers = numOfUsers
		System.Byte byte00022 = this.localUser.CharacterName.bytes.offset0032.byte0002
		displayClass.localUser.CharacterName.bytes.offset0016.byte0002 = byte0002
		System.Byte byte0050 = this.localUser.CharacterName.bytes.byte0050
		displayClass.localUser.CharacterName.bytes.offset0032.byte0002 = byte00022
		  = this.
		displayClass.localUser.CharacterName.bytes.byte0050 = byte0050
		displayClass. = byte00022
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_TryAuthenticate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_TryAuthenticate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_TryAuthenticate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_TryAuthenticate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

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

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_TryAuthenticate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.ServerBootstrapSystem componentSystem, ProjectM.ServerBootstrapSystem/<>c__DisplayClass107_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ServerBootstrapSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass107_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_TryAuthenticate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_TryAuthenticate_LambdaJob0/ProjectM.RunWithoutJobSystem_000003B4$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_TryAuthenticate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_TryAuthenticate_LambdaJob0 <>c__DisplayClass_TryAuthenticate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_TryAuthenticate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_TryAuthenticate_LambdaJob0>()
		return


