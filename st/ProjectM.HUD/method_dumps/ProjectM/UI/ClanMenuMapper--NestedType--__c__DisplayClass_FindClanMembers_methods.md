Type: <>c__DisplayClass_FindClanMembers


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanMenuMapper/ProjectM.UI.<>c__DisplayClass_FindClanMembers
	System.Void OriginalLambdaBody()

		System.Boolean hasLocalUser = this.HasLocalUser

		if (hasLocalUser != False)
		    Unity.Collections.NativeList`1<Unity.Entities.Entity> clanMembers = this.clanMembers
		      = this.
		      = this.

		    .GetAlliedUsers()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanMenuMapper/ProjectM.UI.<>c__DisplayClass_FindClanMembers
	System.Void ReadFromDisplayClass(ProjectM.UI.ClanMenuMapper/<>c__DisplayClass25_0 displayClass)
		ProjectM.UI.UIDataSystem/LocalUserData localUserData = displayClass.localUserData
		  = displayClass.
		Unity.Entities.Entity controlledEntity = displayClass.localUserData.ControlledEntity
		this.localUserData = localUserData
		Unity.Mathematics.float3 characterPosition = displayClass.localUserData.CharacterPosition
		this. = controlledEntity
		  = displayClass.
		this. = characterPosition
		System.Single single = displayClass.localUserData.ControlledPosition.y
		this. = controlledEntity
		  = displayClass.
		this. = single
		  = displayClass.
		this. = controlledEntity
		this. = single
		this. = 
		this.teamChecker = single
		this.teamChecker = controlledEntity
		this.teamChecker = single
		this.teamChecker = controlledEntity
		this.teamChecker = single
		this.teamChecker = controlledEntity
		this.teamChecker = single
		this.teamChecker = controlledEntity

		if (displayClass == 0)
		    Unity.Collections.NativeList`1<Unity.Entities.Entity> clanMembers = displayClass.clanMembers
		    this.clanMembers = clanMembers
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanMenuMapper/ProjectM.UI.<>c__DisplayClass_FindClanMembers
	System.Void WriteToDisplayClass(ProjectM.UI.ClanMenuMapper/<>c__DisplayClass25_0 displayClass)
		  = this.
		  = this.
		displayClass.localUserData = constant2
		  = this.
		displayClass.localUserData.ControlledEntity = 
		  = this.
		displayClass.localUserData.CharacterPosition = constant2
		  = this.
		displayClass. = 
		  = this.
		displayClass.localUserData.ControlledPosition.y = constant2
		  = this.
		displayClass. = 
		displayClass. = constant2
		displayClass. = 
		displayClass.teamChecker = constant2
		displayClass.teamChecker = 
		displayClass.teamChecker = constant2
		displayClass.teamChecker = 
		displayClass.teamChecker = constant2
		displayClass.teamChecker = 
		displayClass.teamChecker = constant2
		displayClass.teamChecker = 

		if (displayClass == 0)
		    Unity.Collections.NativeList`1<Unity.Entities.Entity> clanMembers = this.clanMembers
		    displayClass.clanMembers = clanMembers
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanMenuMapper/ProjectM.UI.<>c__DisplayClass_FindClanMembers
	System.Void Execute()

		this.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanMenuMapper/ProjectM.UI.<>c__DisplayClass_FindClanMembers
	System.Void ScheduleTimeInitialize(ProjectM.UI.ClanMenuMapper componentSystem, ProjectM.UI.ClanMenuMapper/<>c__DisplayClass25_0 displayClass)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass25_0 displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanMenuMapper/ProjectM.UI.<>c__DisplayClass_FindClanMembers
	static System.Void RunWithoutJobSystem(System.Void* jobData)

		ProjectM.UI.ClanMenuMapper/ProjectM.UI.<>c__DisplayClass_FindClanMembers/ProjectM.UI.RunWithoutJobSystem_0000072B$BurstDirectCall.Invoke(jobData) //(Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanMenuMapper/ProjectM.UI.<>c__DisplayClass_FindClanMembers
	static System.Void RunWithoutJobSystem$BurstManaged(System.Void* jobData)

		jobData.Execute()
		return


