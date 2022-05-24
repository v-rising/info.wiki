Type: PylonAreaAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.PylonAreaAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.ColorAsset allyColor = this.AllyColor
		UnityEngine.Color color = allyColor.Color
		ProjectM.ColorAsset nonAllyColor = this.NonAllyColor
		UnityEngine.Color color2 = nonAllyColor.Color

		System.Boolean boolean = .AddComponentData<ProjectM.MapPylonArea>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PylonAreaAuthoring
	System.Void .ctor()

		base..ctor()
		return


