Type: Client


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.SmurfProjectileAuthoring/Client
	static System.Void Spawn(ProjectM.Scripting.ClientGameManager& game, ProjectM.Scripting.SelfClient& self)

		Unity.Transforms.Translation component = .GetComponent<Unity.Transforms.Translation>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.SmurfProjectileAuthoring/Client
	static System.Void Update(ProjectM.Scripting.ClientGameManager& game, ProjectM.Scripting.SelfClient& self)
		ulong local2 = 0

		ProjectM.Gameplay.Scripting.SmurfProjectile_DataClient component = .GetComponent<ProjectM.Gameplay.Scripting.SmurfProjectile_DataClient>()
		  = component.

		Unity.Transforms.Translation component2 = .GetComponent<Unity.Transforms.Translation>()
		ulong local5 = 0
		  = component2.

		game.PlaySequence()

		game.SetComponentDeferred<ProjectM.Gameplay.Scripting.SmurfProjectile_DataClient>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.SmurfProjectileAuthoring/Client
	static System.Void Destroy(ProjectM.Scripting.ClientGameManager& game, ProjectM.Scripting.SelfClient& self)

		Unity.Transforms.Translation component = .GetComponent<Unity.Transforms.Translation>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.SmurfProjectileAuthoring/Client
	System.Void .ctor()

		base..ctor()
		return


