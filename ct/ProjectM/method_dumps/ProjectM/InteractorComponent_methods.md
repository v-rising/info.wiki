Type: InteractorComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.InteractorComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField targetSequence = this.TargetSequence
		System.Single radius = this.Radius
		System.Single mouseAimRadius = this.MouseAimRadius

		ProjectM.SequenceGUID sequenceGUID = targetSequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = .AddComponentData<ProjectM.Interactor>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.InteractorComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)



	Generated Pseudocode:

	Declaring Type: ProjectM.InteractorComponent
	System.Void .ctor()
		ProjectM.Sequencer.SequenceField sequenceField = new ProjectM.Sequencer.SequenceField()

		sequenceField..ctor()
		this.TargetSequence = sequenceField

		base..ctor()
		return


