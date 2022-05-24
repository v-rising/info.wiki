Type: <>c__DisplayClass_FindClanMembers


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanClientSystem/ProjectM.UI.<>c__DisplayClass_FindClanMembers
	System.Void OriginalLambdaBody()

		System.Boolean hasLocalUser = this.HasLocalUser

		if (hasLocalUser != False)
		    Unity.Collections.NativeList`1<Unity.Entities.Entity> clanMembers = this.clanMembers
		      = this.
		      = this.

		    .GetAlliedUsers()
		      = this.
		      = this.

		    System.Boolean boolean = .TryGetClanEntity()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanClientSystem/ProjectM.UI.<>c__DisplayClass_FindClanMembers
	System.Void ReadFromDisplayClass(ProjectM.UI.ClanClientSystem/<>c__DisplayClass12_0& displayClass)
		  = displayClass.
		  = displayClass.
		this.localUserData = constant1
		  = displayClass.
		this. = 
		  = displayClass.
		this. = constant1
		  = displayClass.
		this. = 
		  = displayClass.
		this. = constant1
		  = displayClass.
		this. = 
		Unity.Collections.NativeList`1<Unity.Entities.Entity> _TeamsChecked = displayClass.teamChecker._TeamsChecked
		this. = constant1
		this. = 
		ProjectM.TeamCheckerMain teamChecker = displayClass.teamChecker
		Unity.Entities.Entity clanEntity = displayClass.clanEntity
		this.clanEntity = clanEntity
		this.teamChecker = teamChecker
		Unity.Collections.NativeList`1<Unity.Entities.Entity> clanMembers = displayClass.clanMembers
		this.teamChecker._TeamsChecked = _TeamsChecked
		this.clanMembers = clanMembers
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanClientSystem/ProjectM.UI.<>c__DisplayClass_FindClanMembers
	System.Void WriteToDisplayClass(ProjectM.UI.ClanClientSystem/<>c__DisplayClass12_0& displayClass)
		  = this.
		  = this.
		displayClass.localUserData = constant1
		  = this.
		displayClass. = 
		  = this.
		displayClass. = constant1
		  = this.
		displayClass. = 
		  = this.
		displayClass. = constant1
		  = this.
		displayClass. = 
		Unity.Collections.NativeList`1<Unity.Entities.Entity> _TeamsChecked = this.teamChecker._TeamsChecked
		displayClass. = constant1
		displayClass. = 
		ProjectM.TeamCheckerMain teamChecker = this.teamChecker
		Unity.Entities.Entity clanEntity = this.clanEntity
		displayClass.clanEntity = clanEntity
		displayClass.teamChecker = teamChecker
		Unity.Collections.NativeList`1<Unity.Entities.Entity> clanMembers = this.clanMembers
		displayClass.teamChecker._TeamsChecked = _TeamsChecked
		displayClass.clanMembers = clanMembers
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanClientSystem/ProjectM.UI.<>c__DisplayClass_FindClanMembers
	System.Void Execute()

		this.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanClientSystem/ProjectM.UI.<>c__DisplayClass_FindClanMembers
	System.Void ScheduleTimeInitialize(ProjectM.UI.ClanClientSystem componentSystem, ProjectM.UI.ClanClientSystem/<>c__DisplayClass12_0& displayClass)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass12_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanClientSystem/ProjectM.UI.<>c__DisplayClass_FindClanMembers
	static System.Void RunWithoutJobSystem(System.Void* jobData)

		ProjectM.UI.ClanClientSystem/ProjectM.UI.<>c__DisplayClass_FindClanMembers/ProjectM.UI.RunWithoutJobSystem_0000048D$BurstDirectCall.Invoke(jobData) //(Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanClientSystem/ProjectM.UI.<>c__DisplayClass_FindClanMembers
	static System.Void RunWithoutJobSystem$BurstManaged(System.Void* jobData)

		jobData.Execute()
		return


