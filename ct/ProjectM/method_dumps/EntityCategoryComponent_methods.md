Type: EntityCategoryComponent


	Generated Pseudocode:

	Declaring Type: EntityCategoryComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.MainEntityCategory mainCategory = this.MainCategory
		ProjectM.UnitCategory unitCategory = this.UnitCategory
		System.Int32 resourceLevel = this.ResourceLevel
		ProjectM.StructureCategory structureCategory = this.StructureCategory
		ProjectM.MaterialCategory materialCategory = this.MaterialCategory

		System.Boolean boolean = .AddComponentData<ProjectM.EntityCategory>()
		return



	Generated Pseudocode:

	Declaring Type: EntityCategoryComponent
	System.Void .ctor()

		base..ctor()
		return


