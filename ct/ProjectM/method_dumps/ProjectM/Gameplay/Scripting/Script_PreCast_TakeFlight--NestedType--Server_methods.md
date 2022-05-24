Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_PreCast_TakeFlight/Server
	static System.Void AbilityCastStarted(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.AbilityCastStartedData& data)



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_PreCast_TakeFlight/Server
	static System.Void AbilityCastEnded(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.AbilityCastEndedData& data)

		ProjectM.Gameplay.Scripting.Script_PreCast_TakeFlight_DataServer component = .GetComponent<ProjectM.Gameplay.Scripting.Script_PreCast_TakeFlight_DataServer>()

		Unity.Entities.Entity owner = game.GetOwner()

		Unity.Transforms.Translation component2 = game.GetComponent<Unity.Transforms.Translation>()
		  = component2.

		ProjectM.SyncedServerDebugSettings singleton = game.GetSingleton<ProjectM.SyncedServerDebugSettings>()

		Unity.Collections.NativeArray`1<Unity.Physics.RaycastHit> entitiesInRay = ProjectM.Scripting.Game/Physics.GetEntitiesInRay()

		if (entitiesInRay != 0)
		    ulong local13 = 0
		    ulong local14 = 0

		    game.CreateScrollingCombatText()
		else

		    game.ForceCastAbilityGroup()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_PreCast_TakeFlight/Server
	System.Void .ctor()

		base..ctor()
		return


