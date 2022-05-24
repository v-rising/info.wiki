Type: ImpactMaterialComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.ImpactMaterialComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0
		ProjectM.Sequencer.ImpactMaterialType type = this.Type
		System.Single single = this.Offset.z
		System.Boolean playOnSelf = this.PlayOnSelf

		System.Boolean boolean = .AddComponentData<ProjectM.Sequencer.ImpactMaterial>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ImpactMaterialComponent
	System.Void .ctor()

		base..ctor()
		return


