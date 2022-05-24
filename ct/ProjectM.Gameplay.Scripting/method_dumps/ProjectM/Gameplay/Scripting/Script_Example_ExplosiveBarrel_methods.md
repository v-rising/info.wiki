Type: Script_Example_ExplosiveBarrel


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Example_ExplosiveBarrel
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField fuseSequence = this.FuseSequence
		ulong local5 = 0

		ProjectM.SequenceGUID sequenceGUID = fuseSequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		ProjectM.KnockbackPowerAsset knockbackPowerAsset = this.KnockbackPowerAsset
		ulong local9 = 0

		ProjectM.KnockbackPower knockbackPower = .Convert()
		  = knockbackPower.
		  = knockbackPower.
		  = knockbackPower.
		  = knockbackPower.
		  = knockbackPower.
		  = knockbackPower.
		  = knockbackPower.
		  = knockbackPower.
		  = knockbackPower.
		  = knockbackPower.
		  = knockbackPower.
		System.Single knockbackDuration = this.KnockbackDuration
		System.Single knockbackRange = this.KnockbackRange
		System.Single fuseDuration = this.FuseDuration

		System.Boolean boolean = .AddComponentData<ProjectM.Gameplay.Scripting.Example_ExplosiveBarrel_DataShared>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Example_ExplosiveBarrel
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.Gameplay.Scripting.Example_ExplosiveBarrel_DataShared>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<Unity.Transforms.Translation>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<Unity.Transforms.Rotation>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Example_ExplosiveBarrel
	System.Void .ctor()

		base..ctor()
		return


