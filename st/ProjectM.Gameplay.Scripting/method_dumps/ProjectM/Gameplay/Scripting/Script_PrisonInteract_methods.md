Type: Script_PrisonInteract


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_PrisonInteract
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.PrefabGuidComponent charmBuffBeast = this.CharmBuffBeast

		System.Int32 guidHash = charmBuffBeast.GuidHash
		ProjectM.PrefabGuidComponent charmBuffHuman = this.CharmBuffHuman

		System.Int32 guidHash2 = charmBuffHuman.GuidHash
		ProjectM.PrefabGuidComponent imprisonedBuff = this.ImprisonedBuff

		System.Int32 guidHash3 = imprisonedBuff.GuidHash

		System.Boolean boolean = .AddComponentData<ProjectM.Gameplay.Scripting.Script_PrisonInteract_DataServer>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_PrisonInteract
	System.Void .ctor()

		base..ctor()
		return


