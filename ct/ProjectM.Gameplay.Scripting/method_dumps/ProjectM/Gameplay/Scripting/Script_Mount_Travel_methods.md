Type: Script_Mount_Travel


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Mount_Travel
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField travelSequence = this.TravelSequence
		ulong local5 = 0

		ProjectM.SequenceGUID sequenceGUID = travelSequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		System.Single _AngleToTarget = this._AngleToTarget
		ulong local9 = 0

		System.Boolean boolean = .AddComponentData<ProjectM.Gameplay.Scripting.Mount_Travel_DataShared>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Mount_Travel
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.Buff>(this) //(StunlockBehaviour componentSource)
		ProjectM.Sequencer.SequenceField travelSequence = this.TravelSequence
		ProjectM.Sequencer.SequenceEditorObject sequence = travelSequence.Sequence
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(sequence, local5) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.Sequencer.SequenceField travelSequence2 = this.TravelSequence
		    ProjectM.Sequencer.SequenceEditorObject sequence2 = travelSequence2.Sequence

		    System.Boolean boolean2 = sequence2.BlackboardParameterWithNameExists("Owner") //(String name)

		    if (boolean2 != False)

		        syncedCollection.Include<ProjectM.EntityOwner>(this) //(StunlockBehaviour componentSource)
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Mount_Travel
	System.Void .ctor()

		base..ctor()
		return


