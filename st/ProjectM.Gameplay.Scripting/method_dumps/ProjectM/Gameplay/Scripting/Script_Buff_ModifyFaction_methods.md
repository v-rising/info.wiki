Type: Script_Buff_ModifyFaction


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_ModifyFaction
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.WeakAssetReference`1<ProjectM.FactionAsset> faction = this.Faction

		ProjectM.PrefabGUID prefabGUID = faction.GetPrefabGUID()
		ulong local8 = 0

		System.Boolean boolean = .AddComponentData<ProjectM.Gameplay.Scripting.Script_Buff_ModifyFaction_DataServer>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_ModifyFaction
	System.Void .ctor()

		base..ctor()
		return


