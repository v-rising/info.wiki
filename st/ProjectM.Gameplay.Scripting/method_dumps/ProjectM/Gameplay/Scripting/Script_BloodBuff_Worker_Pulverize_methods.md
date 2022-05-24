Type: Script_BloodBuff_Worker_Pulverize


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Worker_Pulverize
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.PrefabGuidComponent empowerBuff = this.EmpowerBuff

		System.Int32 guidHash = empowerBuff.GuidHash
		System.Single requiredBloodPercentage = this.RequiredBloodPercentage
		System.Single pulverizeChance = this.PulverizeChance
		ProjectM.Sequencer.SequenceField sequence = this.Sequence
		ProjectM.DealDamageParameters pulverizeDamage = this.PulverizeDamage
		System.Single siegeFactor = this.PulverizeDamage.SiegeFactor
		System.Single mechanical = this.PulverizeDamage.MaterialModifiers.Mechanical
		System.Single basicStructure = this.PulverizeDamage.MaterialModifiers.BasicStructure
		System.Single siegeAltar = this.PulverizeDamage.MaterialModifiers.SiegeAltar
		System.Single lightArmor = this.PulverizeDamage.MaterialModifiers.LightArmor

		ProjectM.SequenceGUID sequenceGUID = sequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = sequence.AddComponentData<ProjectM.Gameplay.Scripting.BloodBuff_Worker_Pulverize_DataShared>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Worker_Pulverize
	System.Void .ctor()
		ProjectM.Sequencer.SequenceField sequenceField = new ProjectM.Sequencer.SequenceField()

		sequenceField..ctor()
		this.Sequence = sequenceField

		base..ctor()
		return


