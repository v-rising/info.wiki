Type: ExperienceComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.ExperienceComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0
		ProjectM.Sequencer.SequenceField levelUpSequence = this.LevelUpSequence
		System.Int32 startingMaxLevelCap = this.StartingMaxLevelCap
		ProjectM.CurveReference progrssoionLevelToEntityLevelCurve = this.ProgrssoionLevelToEntityLevelCurve
		ProjectM.CurveReference unitLevelDiffXPFactorCurve_HigherLevel = this.UnitLevelDiffXPFactorCurve_HigherLevel
		ProjectM.CurveReference unitLevelDiffXPFactorCurve_LowerLevel = this.UnitLevelDiffXPFactorCurve_LowerLevel
		ProjectM.CurveReference requiredXPForLevelCurve = this.RequiredXPForLevelCurve
		System.Int32 maxProgressionLevel = this.MaxProgressionLevel

		ProjectM.SequenceGUID sequenceGUID = levelUpSequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = .AddComponentData<ProjectM.Experience>(entity, local4) //(Entity entity, T componentData)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ExperienceComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.Experience>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ExperienceComponent
	System.Void .ctor()
		this.MaxProgressionLevel = 60

		base..ctor()
		return


