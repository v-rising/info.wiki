Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BatformSCTScript/Server
	static System.Void AbilityCastStarted(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.AbilityCastStartedData& data)
		ulong local3 = 0

		System.Boolean boolean = game.TryGetComponent<ProjectM.Gameplay.Scripting.Script_BatformSCT_DataServer>()

		if (boolean != False)
		    Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> ItemLookupMap = game.<ItemLookupMap>k__BackingField
		    Unity.Entities.EntityManager _EntityManager = game._EntityManager

		    System.Boolean boolean2 = ProjectM.InventoryUtilities.HasItemOfCategory()

		    if (boolean2 != False)

		        game.InterruptCast()
		        ProjectM.PrefabGUID cannotTeleport_Type = game.SCTTypes.CannotTeleport_Type

		        Unity.Transforms.Translation component = .GetComponent<Unity.Transforms.Translation>()
		        ulong local12 = 0
		        System.Int32 local13 = cannotTeleport_Type.GuidHash
		          = component.
		        ulong local14 = 0

		        game.CreateScrollingCombatText()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BatformSCTScript/Server
	System.Void .ctor()

		base..ctor()
		return


