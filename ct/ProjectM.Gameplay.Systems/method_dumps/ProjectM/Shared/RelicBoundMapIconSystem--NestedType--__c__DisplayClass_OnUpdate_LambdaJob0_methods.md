Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.RelicBoundMapIconSystem/ProjectM.Shared.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.Team& team, ProjectM.CastleBuilding.CastleHeartConnection& castleHeartConnection)

		this.Clear()
		  = team.

		.GetAlliedUsers()

		Unity.Collections.NativeArray`1<T> nativeArray = Unity.Collections.NativeList`1.op_Implicit()

		.AddRange()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.RelicBoundMapIconSystem/ProjectM.Shared.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Shared.RelicBoundMapIconSystem/<>c__DisplayClass5_0& displayClass)
		this.cachedUsers = constant1
		this.teamChecker = constant1
		this.teamChecker = 
		this.teamChecker = constant1
		this.teamChecker = 
		this.teamChecker = constant1
		this.teamChecker = 
		this.teamChecker = constant1
		this.teamChecker = 
		Unity.Collections.NativeList`1<Unity.Entities.Entity> usersWithRelicRadar = displayClass.usersWithRelicRadar
		this.usersWithRelicRadar = usersWithRelicRadar
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.RelicBoundMapIconSystem/ProjectM.Shared.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Shared.RelicBoundMapIconSystem/<>c__DisplayClass5_0& displayClass)
		displayClass.cachedUsers = constant1
		displayClass.teamChecker = constant1
		displayClass.teamChecker = 
		displayClass.teamChecker = constant1
		displayClass.teamChecker = 
		displayClass.teamChecker = constant1
		displayClass.teamChecker = 
		displayClass.teamChecker = constant1
		displayClass.teamChecker = 
		Unity.Collections.NativeList`1<Unity.Entities.Entity> usersWithRelicRadar = this.usersWithRelicRadar
		displayClass.usersWithRelicRadar = usersWithRelicRadar
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.RelicBoundMapIconSystem/ProjectM.Shared.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Shared.RelicBoundMapIconSystem/ProjectM.Shared.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.RelicBoundMapIconSystem/ProjectM.Shared.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Shared.RelicBoundMapIconSystem/ProjectM.Shared.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.Team team = runtimes.For(local5) //(Int32 i)

		    ProjectM.CastleBuilding.CastleHeartConnection castleHeartConnection = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.RelicBoundMapIconSystem/ProjectM.Shared.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Shared.RelicBoundMapIconSystem componentSystem, ProjectM.Shared.RelicBoundMapIconSystem/<>c__DisplayClass5_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(RelicBoundMapIconSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass5_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.RelicBoundMapIconSystem/ProjectM.Shared.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		if (constant1 == 0)
		endif
        

		ProjectM.Shared.RelicBoundMapIconSystem/ProjectM.Shared.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.Shared.RunWithoutJobSystem_00000EFF$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.RelicBoundMapIconSystem/ProjectM.Shared.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Shared.RelicBoundMapIconSystem/ProjectM.Shared.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Shared.RelicBoundMapIconSystem/ProjectM.Shared.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Shared.RelicBoundMapIconSystem/ProjectM.Shared.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


