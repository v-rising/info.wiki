Type: <>c__DisplayClass21_0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventoryMenuMapper/<>c__DisplayClass21_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventoryMenuMapper/<>c__DisplayClass21_0
	System.Void <GetMount>b__0(Unity.Entities.Entity entity, Unity.Transforms.Translation& translation, ProjectM.Team& team)
		ProjectM.Team userTeam = this.userTeam
		  = this.
		  = team.

		System.Boolean isAllies = .IsAllies()

		if (isAllies != False)
		    System.Single single = this.localUserCharacterPosition.z
		      = translation.
		    System.Single nearestDist = this.nearestDist

		    if (nearestDist > )
		        this.nearestDist = 
		        this.horse = entity
		    endif
            
		    return


