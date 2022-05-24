Type: Abilities


	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.Game/Abilities
	static System.Boolean IsCasting(ProjectM.Scripting.ServerGameManager game, Unity.Entities.Entity entity)

		System.Boolean boolean = game.TryGetComponent<ProjectM.AbilityBar_Shared>()

		if (boolean != False)

		    System.Boolean isCasting = .IsCasting()
		    return isCasting
		endif
        
		ulong local6 = 0
		return local6


