Type: Script_Unholy_Harvest


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Unholy_Harvest
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.PrefabGuidComponent unitType = this.UnitType
		System.Single radius = this.Radius

		System.Int32 guidHash = unitType.GuidHash
		ProjectM.PrefabGuidComponent possessBuffType = this.PossessBuffType

		System.Int32 guidHash2 = possessBuffType.GuidHash
		ProjectM.PrefabGuidComponent ignoreBuff = this.IgnoreBuff

		System.Int32 guidHash3 = ignoreBuff.GuidHash

		System.Boolean boolean = .AddComponentData<ProjectM.Gameplay.Scripting.Script_Unholy_Harvest_DataServer>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Unholy_Harvest
	System.Void .ctor()
		this.Radius = 0.5

		base..ctor()
		return


