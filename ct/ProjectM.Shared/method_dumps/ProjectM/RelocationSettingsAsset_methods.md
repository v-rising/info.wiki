Type: RelocationSettingsAsset


	Generated Pseudocode:

	Declaring Type: ProjectM.RelocationSettingsAsset
	System.Single get_CombatAreaRelocationDistance()
		ProjectM.RelocationData_CombatArea combatAreaData = this.CombatAreaData

		if (combatAreaData.UseCombatAreaRelocation != False)
		    System.Single distance = combatAreaData.Distance
		    return distance
		endif
        
		return constant4
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.RelocationSettingsAsset
	System.Void .ctor()

		base..ctor()
		return


