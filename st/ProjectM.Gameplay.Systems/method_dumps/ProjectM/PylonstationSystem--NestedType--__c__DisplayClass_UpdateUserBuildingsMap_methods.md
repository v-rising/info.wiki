Type: <>c__DisplayClass_UpdateUserBuildingsMap


	Generated Pseudocode:

	Declaring Type: ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_UpdateUserBuildingsMap
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.CastleBuilding.CastleHeart& heart, ProjectM.UserOwner& user)
		  = user.

		System.Boolean boolean = this.ContainsKey(user) //(TKey key)

		if (boolean != False)

		    Unity.Entities.Entity valueOrDefault = NativeHashMapExtensions.GetValueOrDefault<Unity.Entities.Entity, System.Int32>()

		    System.Boolean boolean2 = this.Remove(user) //(TKey key)
		endif
        

		this.Add()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_UpdateUserBuildingsMap
	System.Void ReadFromDisplayClass(ProjectM.PylonstationSystem/<>c__DisplayClass8_0& displayClass)
		Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,System.Int32> pylonsMap = displayClass.pylonsMap
		this.pylonsMap = pylonsMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_UpdateUserBuildingsMap
	System.Void WriteToDisplayClass(ProjectM.PylonstationSystem/<>c__DisplayClass8_0& displayClass)
		displayClass.pylonsMap = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_UpdateUserBuildingsMap
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_UpdateUserBuildingsMap/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_UpdateUserBuildingsMap
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_UpdateUserBuildingsMap/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.CastleBuilding.CastleHeart castleHeart = .For(local5) //(Int32 i)

		    ProjectM.UserOwner userOwner = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_UpdateUserBuildingsMap
	System.Void ScheduleTimeInitialize(ProjectM.PylonstationSystem componentSystem, ProjectM.PylonstationSystem/<>c__DisplayClass8_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(PylonstationSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass8_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_UpdateUserBuildingsMap
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_UpdateUserBuildingsMap/ProjectM.RunWithoutJobSystem_00000C6F$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_UpdateUserBuildingsMap
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_UpdateUserBuildingsMap <>c__DisplayClass_UpdateUserBuildingsMap = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_UpdateUserBuildingsMap>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_UpdateUserBuildingsMap>()
		return


