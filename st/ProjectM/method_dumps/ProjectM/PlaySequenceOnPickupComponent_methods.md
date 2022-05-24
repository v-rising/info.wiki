Type: PlaySequenceOnPickupComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.PlaySequenceOnPickupComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField pickupSequenceGuid = this.PickupSequenceGuid

		ProjectM.SequenceGUID sequenceGUID = pickupSequenceGuid.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField inventoryFullSequenceGuid = this.InventoryFullSequenceGuid

		ProjectM.SequenceGUID sequenceGUID2 = inventoryFullSequenceGuid.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = .AddComponentData<ProjectM.PlaySequenceOnPickup>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PlaySequenceOnPickupComponent
	System.Void .ctor()

		base..ctor()
		return


