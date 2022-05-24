Type: <>c__DisplayClass_SetHealthBarHudColor


	Generated Pseudocode:

	Declaring Type: ProjectM.AssignTeamColorSystem/ProjectM.<>c__DisplayClass_SetHealthBarHudColor
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.UI.HealthBarHUD& hud, ProjectM.Team& team)
		  = team.

		System.Boolean isNeutral = this.IsNeutral()

		if (isNeutral == False)
		      = team.

		    System.Boolean isUnit = this.IsUnit()

		    if (isUnit == False)
		        ProjectM.Team localTeam = this.localTeam
		          = this.
		          = team.

		        System.Boolean isAllies = this.IsAllies()

		        if (isAllies == False)
		            hud.TeamType = 2
		        else
		            Unity.Entities.Entity localPlayer = this.localPlayer

		            System.Boolean boolean = Unity.Entities.Entity.op_Equality(localPlayer, entity) //(Entity lhs, Entity rhs)
		            System.Boolean local18 = boolean == False
		            hud.TeamType = local18
		        else
		            hud.TeamType = 3
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.AssignTeamColorSystem/ProjectM.<>c__DisplayClass_SetHealthBarHudColor
	System.Void ReadFromDisplayClass(ProjectM.AssignTeamColorSystem/<>c__DisplayClass2_0& displayClass)
		this. = 
		this. = 
		this. = 
		this. = 
		this. = 
		this. = 
		this. = 
		this. = 
		  = displayClass.
		ProjectM.Team localTeam = displayClass.localTeam
		this.localTeam = localTeam
		this. = constant1
		Unity.Entities.Entity localPlayer = displayClass.localPlayer
		this.localPlayer = localPlayer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AssignTeamColorSystem/ProjectM.<>c__DisplayClass_SetHealthBarHudColor
	System.Void WriteToDisplayClass(ProjectM.AssignTeamColorSystem/<>c__DisplayClass2_0& displayClass)
		  = this.
		displayClass.teamChecker = constant2
		  = this.
		displayClass.teamChecker = 
		  = this.
		displayClass.teamChecker = constant2
		  = this.
		displayClass.teamChecker = 
		  = this.
		displayClass.teamChecker = constant2
		  = this.
		displayClass.teamChecker = 
		  = this.
		displayClass.teamChecker = constant2
		displayClass.teamChecker = 
		  = this.
		ProjectM.Team localTeam = this.localTeam
		displayClass.localTeam = localTeam
		displayClass. = this
		Unity.Entities.Entity localPlayer = this.localPlayer
		displayClass.localPlayer = localPlayer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AssignTeamColorSystem/ProjectM.<>c__DisplayClass_SetHealthBarHudColor
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.AssignTeamColorSystem/ProjectM.<>c__DisplayClass_SetHealthBarHudColor/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AssignTeamColorSystem/ProjectM.<>c__DisplayClass_SetHealthBarHudColor
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.AssignTeamColorSystem/ProjectM.<>c__DisplayClass_SetHealthBarHudColor/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.UI.HealthBarHUD healthBarHUD = .For(local5) //(Int32 i)

		    ProjectM.Team team = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AssignTeamColorSystem/ProjectM.<>c__DisplayClass_SetHealthBarHudColor
	System.Void ScheduleTimeInitialize(ProjectM.AssignTeamColorSystem componentSystem, ProjectM.AssignTeamColorSystem/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(AssignTeamColorSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AssignTeamColorSystem/ProjectM.<>c__DisplayClass_SetHealthBarHudColor
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AssignTeamColorSystem/ProjectM.<>c__DisplayClass_SetHealthBarHudColor/ProjectM.RunWithoutJobSystem_00000107$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AssignTeamColorSystem/ProjectM.<>c__DisplayClass_SetHealthBarHudColor
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AssignTeamColorSystem/ProjectM.<>c__DisplayClass_SetHealthBarHudColor <>c__DisplayClass_SetHealthBarHudColor = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.AssignTeamColorSystem/ProjectM.<>c__DisplayClass_SetHealthBarHudColor>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.AssignTeamColorSystem/ProjectM.<>c__DisplayClass_SetHealthBarHudColor>()
		return


