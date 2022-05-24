Type: Script_Unholy_BoneSpear_Debuff


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Unholy_BoneSpear_Debuff
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.PrefabGuidComponent spawnSpellTypeComponent = this.SpawnSpellTypeComponent
		ulong local5 = 0
		System.Single amplifyFactor = this.AmplifyFactor

		System.Int32 guidHash = spawnSpellTypeComponent.GuidHash

		System.Boolean boolean = .AddComponentData<ProjectM.Gameplay.Scripting.Script_Unholy_BoneSpear_Debuff_DataServer>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Unholy_BoneSpear_Debuff
	System.Void .ctor()
		this.AmplifyFactor = 0.25

		base..ctor()
		return


