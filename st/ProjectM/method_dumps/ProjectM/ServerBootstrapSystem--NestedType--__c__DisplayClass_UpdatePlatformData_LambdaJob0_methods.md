Type: <>c__DisplayClass_UpdatePlatformData_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdatePlatformData_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.User& userData, ProjectM.Controller& controller)
		ulong local6 = 0
		  = controller.

		Unity.Entities.EntityManager entityManager = .EntityManager

		System.Boolean boolean = .Exists()

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager2 = .EntityManager

		    System.Boolean boolean2 = .HasComponent<ProjectM.Equipment>()

		    if (boolean2 != False)
		        ulong local14 = 0

		        Unity.Entities.EntityManager entityManager3 = .EntityManager

		        ProjectM.Equipment componentData = .GetComponentData<ProjectM.Equipment>(local14) //(Entity entity)
		        ProjectM.Auth.SteamPlatformSystem steamPlatform = this.steamPlatform
		        ProjectM.NetworkedEntity armorFootgearSlotEntity = componentData.ArmorFootgearSlotEntity
		          = userData.
		        Unity.Collections.FixedString64 characterName = userData.CharacterName
		        System.Byte byte0014 = userData.CharacterName.bytes.offset0032.byte0014
		        System.Byte byte00142 = userData.CharacterName.bytes.offset0016.byte0014

		        System.String string = .ToString()

		        System.Single fullLevel = .GetFullLevel()

		        System.Boolean boolean3 = steamPlatform.UpdateUser()
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdatePlatformData_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.ServerBootstrapSystem/<>c__DisplayClass70_0& displayClass)
		this.<>4__this = constant1
		ProjectM.Auth.SteamPlatformSystem steamPlatform = displayClass.steamPlatform
		this.steamPlatform = steamPlatform



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdatePlatformData_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.ServerBootstrapSystem/<>c__DisplayClass70_0& displayClass)
		displayClass.<>4__this = constant1
		ProjectM.Auth.SteamPlatformSystem steamPlatform = this.steamPlatform
		displayClass.steamPlatform = steamPlatform



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdatePlatformData_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdatePlatformData_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdatePlatformData_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdatePlatformData_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Network.User user = .For(local5) //(Int32 i)

		    ProjectM.Controller controller = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdatePlatformData_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.ServerBootstrapSystem componentSystem, ProjectM.ServerBootstrapSystem/<>c__DisplayClass70_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ServerBootstrapSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass70_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdatePlatformData_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdatePlatformData_LambdaJob0 <>c__DisplayClass_UpdatePlatformData_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdatePlatformData_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdatePlatformData_LambdaJob0>()
		return


