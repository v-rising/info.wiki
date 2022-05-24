Type: BonfireAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.BonfireAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.WeakAssetReference`1<ProjectM.ItemDataComponent> inputItem = this.InputItem

		System.Boolean isReferenceSet = inputItem.IsReferenceSet

		if (isReferenceSet != False)
		    ProjectM.WeakAssetReference`1<ProjectM.ItemDataComponent> inputItem2 = this.InputItem

		    ProjectM.PrefabGUID prefabGUID = inputItem2.GetPrefabGUID()
		    ProjectM.Sequencer.SequenceField activeSequence = this.ActiveSequence

		    ProjectM.SequenceGUID sequenceGUID = activeSequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)

		    System.Boolean boolean = activeSequence.AddComponentData<ProjectM.Bonfire>()

		    System.Boolean boolean2 = activeSequence.AddComponentData<ProjectM.BurnContainer>()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BonfireAuthoring
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.Bonfire>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<ProjectM.BurnContainer>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BonfireAuthoring
	System.Void .ctor()
		this.BurnTime = 5
		this.TimeToGetToFullStrength = 10
		this.TimeToGetToZeroStrength = 10
		this.StartScale = 10
		this.EndScale = 70

		base..ctor()
		return


