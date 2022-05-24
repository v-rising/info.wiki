Type: Client


	Generated Pseudocode:

	Declaring Type: ProjectM.Script_YieldResourcesOnSalvage/Client
	static System.Void Destroy(ProjectM.Scripting.ClientGameManager& game, ProjectM.Scripting.SelfClient& self)

		ProjectM.YieldResourcesOnSalvage component = .GetComponent<ProjectM.YieldResourcesOnSalvage>()
		ProjectM.PrefabGUID impactMapping = component.ImpactMapping

		if (constant9 == )
		    ProjectM.PrefabGUID impactMapping2 = component.ImpactMapping

		    Unity.Transforms.Translation component2 = .GetComponent<Unity.Transforms.Translation>()
		      = component2.

		    UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity

		    [instruction error - managed method being called is null]
		    ulong local10 = 0
		    System.Int32 local11 = impactMapping2.GuidHash

		    game.PlayImpactSequence()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Script_YieldResourcesOnSalvage/Client
	System.Void .ctor()

		base..ctor()
		return


