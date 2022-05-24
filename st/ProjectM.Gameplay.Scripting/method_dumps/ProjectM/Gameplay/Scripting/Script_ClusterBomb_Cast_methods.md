Type: Script_ClusterBomb_Cast


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_ClusterBomb_Cast
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.PrefabGuidComponent clusterPrefab = this.ClusterPrefab

		System.Int32 guidHash = clusterPrefab.GuidHash
		System.Int32 count = this.Count

		System.Boolean boolean = .AddComponentData<ProjectM.Gameplay.Scripting.Script_ClusterBomb_Cast_DataServer>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_ClusterBomb_Cast
	System.Void .ctor()
		this.Count = 3

		base..ctor()
		return


