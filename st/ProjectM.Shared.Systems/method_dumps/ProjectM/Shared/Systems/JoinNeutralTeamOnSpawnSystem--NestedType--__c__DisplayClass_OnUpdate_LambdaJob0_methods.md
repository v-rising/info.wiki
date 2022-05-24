Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.JoinNeutralTeamOnSpawnSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Team& team, ProjectM.JoinDefaultTeamOnSpawn& joinDefaultTeam)
		ulong local4 = 0
		  = team.

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (NetworkedEntity != 0)

		    if (constant6 == 1)
		    else

		        if (constant6 == 2)
		        endif
                

		        [instruction error - managed method being called is null]
		        //UNKNOWN CLASS OFFSET READ HERE

		        ProjectM.ModifiableNetworkedEntity modifiableNetworkedEntity = ProjectM.ModifiableNetworkedEntity.ForceSet()
		        System.UInt16 _Identifier = modifiableNetworkedEntity._Identifier
		        team.Value = constant18
		        team. = _Identifier
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.JoinNeutralTeamOnSpawnSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Shared.Systems.JoinNeutralTeamOnSpawnSystem/<>c__DisplayClass2_0& displayClass)
		this.neutralTeam = constant1
		Unity.Entities.Entity unitsTeam = displayClass.unitsTeam
		this.unitsTeam = unitsTeam
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.JoinNeutralTeamOnSpawnSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Shared.Systems.JoinNeutralTeamOnSpawnSystem/<>c__DisplayClass2_0& displayClass)
		displayClass.neutralTeam = constant1
		Unity.Entities.Entity unitsTeam = this.unitsTeam
		displayClass.unitsTeam = unitsTeam
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.JoinNeutralTeamOnSpawnSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Shared.Systems.JoinNeutralTeamOnSpawnSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.JoinNeutralTeamOnSpawnSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Shared.Systems.JoinNeutralTeamOnSpawnSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Team team = .For(local5) //(Int32 i)

		    ProjectM.JoinDefaultTeamOnSpawn joinDefaultTeamOnSpawn = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.JoinNeutralTeamOnSpawnSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Shared.Systems.JoinNeutralTeamOnSpawnSystem componentSystem, ProjectM.Shared.Systems.JoinNeutralTeamOnSpawnSystem/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(JoinNeutralTeamOnSpawnSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.JoinNeutralTeamOnSpawnSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Shared.Systems.JoinNeutralTeamOnSpawnSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.Shared.Systems.RunWithoutJobSystem_00000110$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.JoinNeutralTeamOnSpawnSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Shared.Systems.JoinNeutralTeamOnSpawnSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Shared.Systems.JoinNeutralTeamOnSpawnSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Shared.Systems.JoinNeutralTeamOnSpawnSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


