Type: Script_UndeadLeader_Teleport


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_UndeadLeader_Teleport
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField startSequence = this.StartSequence

		ProjectM.SequenceGUID sequenceGUID = startSequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		System.Single teleportDistanceFromTarget = this.TeleportDistanceFromTarget
		ProjectM.CurveReference curveReference = this.CurveReference

		System.Boolean boolean = .AddComponentData<ProjectM.Gameplay.Scripting.Script_UndeadLeader_Teleport_DataServer>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_UndeadLeader_Teleport
	System.Void .ctor()

		base..ctor()
		return


