Type: CastleBuildingAttachSettingsComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingAttachSettingsComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		System.Boolean moveWithParentWhenAttached = this.MoveWithParentWhenAttached
		System.Boolean destroyWithParentWhenAttached = this.DestroyWithParentWhenAttached
		System.Boolean linkDestroyToParentWhenAttached = this.LinkDestroyToParentWhenAttached
		System.Boolean restrictMoveWhenAttached = this.RestrictMoveWhenAttached
		System.Boolean restrictDismantleWhenAttached = this.RestrictDismantleWhenAttached
		System.Boolean moveWithParentAlsoMovesOtherParents = this.MoveWithParentAlsoMovesOtherParents

		System.Boolean boolean = .AddComponentData<ProjectM.CastleBuilding.CastleBuildingAttachSettings>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingAttachSettingsComponent
	System.Void .ctor()
		this.MoveWithParentWhenAttached = True

		base..ctor()
		return


