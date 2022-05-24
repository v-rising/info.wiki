Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Raven_Projectile_Channel/Server
	static System.Void OnTick(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.Script_Raven_Projectile_Channel_DataServer component = game.GetComponent<ProjectM.Gameplay.Scripting.Script_Raven_Projectile_Channel_DataServer>()

		Unity.Entities.Entity owner = game.GetOwner()
		ProjectM.PrefabGUID local6 = component.SpellType

		game.ForceCastAbilityGroup(owner, local6) //(Entity character, PrefabGUID forceCastAbility)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Raven_Projectile_Channel/Server
	System.Void .ctor()

		base..ctor()
		return


